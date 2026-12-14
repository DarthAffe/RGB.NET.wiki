# Migrating from RGB.NET v3 to v4

RGB.NET v4 is a rewrite of how devices are found, updated and drawn on. The core ideas stay the same: a surface with devices, LEDs with ids and positions, groups and brushes to draw. But most of the API around them changed.

This guide follows the order you'll meet the changes in when updating an app. Every app needs [Before you start](#before-you-start) to [Colors](#colors). [Rendering](#rendering) is for apps drawing with groups and brushes, [Layouts](#layouts) for apps using layout files. [Your own providers](#your-own-providers-devices-and-update-queues) is only relevant if you implement a device provider yourself.

## Contents
- [Before you start](#before-you-start)
- [The basic setup](#the-basic-setup)
- [Changes you won't see at compile time](#changes-you-wont-see-at-compile-time)
- [Surface](#surface)
- [Providers](#providers)
- [Devices](#devices)
- [LEDs](#leds)
- [Colors](#colors)
- [Update triggers](#update-triggers)
- [Rendering](#rendering)
- [Layouts](#layouts)
- [Notes per provider](#notes-per-provider)
- [Your own providers, devices and update queues](#your-own-providers-devices-and-update-queues)
- [Removed without replacement](#removed-without-replacement)

## Before you start

- **.NET 10 or newer.** The packages target .NET 10 and run on .NET 11 (v3: .NET 8, 9 and 10).
- **Update all RGB.NET packages together.** A 3.x package next to 4.x packages restores without an error, but fails at runtime.
- **RGB.NET.Presets is replaced by RGB.NET.Rendering.** Groups, brushes, textures, gradients and decorators are all in RGB.NET.Rendering now, including the ones that were in RGB.NET.Core (`ListLedGroup`, `SolidColorBrush`, `TextureBrush`, …). Everything is in the namespace `RGB.NET.Rendering`, the sub-namespaces of Presets (`.Decorators`, `.Groups`, `.Textures`, `.Textures.Gradients`, `.Textures.Sampler`) are gone.
- **Logging instead of exception events.** The surface, the triggers and every provider take an optional `ILoggerFactory` (Microsoft.Extensions.Logging). There are no `Exception` events anymore.
- **C# 14.** The color helpers are C# 14 extension members (`color.Hue`, `Color.FromHsv(…)`). That's the default language version for .NET 10.
- **Firmware.** The Arduino sketch of RGB.NET.Devices.WS281X and the PicoPi firmware use a new protocol. Flash the versions that come with RGB.NET 4, see [Notes per provider](#notes-per-provider).
- **Native SDK-dlls** are found in the same places as before (like `x64\iCUESDK.x64_2019.dll`). The Asus provider no longer needs an interop-dll.
- **Windows-only providers are marked as such** with `[SupportedOSPlatform("windows")]`. An app that targets `net10.0` instead of `net10.0-windows` gets a CA1416 warning where it uses them, check `OperatingSystem.IsWindows()` first.

New packages: RGB.NET.Rendering (replaces RGB.NET.Presets), RGB.NET.Hosting, RGB.NET.Layout.Tool (the `rgbnet-layout` tool) and the providers DDP, DynamicLighting, LIFX, Nanoleaf, PhilipsHue and PlayStation.  
Apps using the .NET Generic Host can let [RGB.NET.Hosting](https://github.com/DarthAffe/RGB.NET/blob/master/RGB.NET.Hosting/README.md) create the surface and the providers, start and stop them with the host and bind their options to the configuration.

## The basic setup

```csharp
// v3
RGBSurface surface = new();
surface.Load(CorsairDeviceProvider.Instance);
surface.AlignDevices();
surface.RegisterUpdateTrigger(new TimerUpdateTrigger());

ListLedGroup allLeds = new(surface, surface.Leds);
RainbowGradient rainbow = new();
rainbow.AddDecorator(new MoveGradientDecorator(surface));
allLeds.Brush = new TextureBrush(new ConicalGradientTexture(new Size(10, 10), rainbow));
```
```csharp
// v4
await using RGBSurface surface = new();
surface.DevicesChanged += (_, _) => surface.AlignDevices();
await surface.AddProviderAsync(new CorsairDeviceProvider());
surface.StartUpdating(updatesPerSecond: 30);

SurfaceLedGroup allLeds = new(surface);
RainbowGradient rainbow = new();
rainbow.AddDecorator(new MoveGradientDecorator());
allLeds.Brush = new TextureBrush(new ConicalGradientTexture(rainbow));
```

What changed here:
- Providers are no singletons anymore. You create one with its options and add it to the surface, which starts it and attaches its devices. The surface owns the provider and disposes it together with itself.
- Devices can come and go while the app runs, so `AlignDevices` is called whenever they change.
- `StartUpdating` creates the timer, it runs at 30 frames per second like v3's `TimerUpdateTrigger` did by default.
- `SurfaceLedGroup` contains every LED of the surface, also the ones of devices attached later. `new ListLedGroup(surface, surface.Leds)` only contained the LEDs that existed at that moment.
- Decorators don't need the surface anymore, and textures have no size.

## Changes you won't see at compile time

These compile, but behave differently than in v3.

**LEDs nothing draws on turn off.** v3 kept the last color of a LED until something set a new one. v4 resets every LED to transparent after its device was sent the frame, so only the LEDs something drew on in that frame are lit. If your app sets `led.Color` once and expects it to stay, either set it every frame (with a group, a renderer or the `Updating` event of the surface), or keep the colors between frames:
```csharp
await using RGBSurface surface = new(new SurfaceOptions { ClearAfterCommit = false });
```

**Setting `led.Color` overwrites.** In v3 it blended the new color over the current one. In v4 the latest value wins. Groups are still blended with each other, see `LedGroup.BlendMode` in [Groups](#groups).

**`led.Color` is the color for the next frame.** In v3 the getter returned the color the device had. In v4 it returns the color requested for the next frame, `led.Output` is the color the device got last.

**Alpha dims the LED.** v3 sent the red, green and blue of a color and ignored its alpha. v4 composites colors over black before they are sent: a transparent color turns the LED off, a color with an alpha of 0.5 shows at half the brightness. That also applies to `Opacity` of groups and brushes. With `SurfaceOptions.CompositeOverBlack = false` colors are sent as they are, and transparent ones leave the LED untouched.

**Colors are rounded.** A percentage is converted to a byte with `(byte)(value * 255 + 0.5)`, v3 used `value * 256` and cut off the rest. Most colors come out the same, some are one step brighter or darker.

**Colors are compared exactly.** v3 compared colors with a small tolerance, v4's `==` and `Equals` compare the exact values. Use `color.IsCloseTo(other)` for the tolerance.

**`Color.ToString()` returns `#AARRGGBB`.** v3 returned `[A: 255, R: 255, G: 0, B: 0]`. `ToString("F")` gives the percentages.

**The device list changes.** Most providers find devices while the app runs, when they are plugged in. Devices that are unplugged stay on the surface with their LEDs and settings and are disconnected (`device.ConnectionState`) until they come back. Don't keep a copy of `surface.Devices` or `surface.Leds` around, react to `DevicesChanged` instead.

**The surface disposes its providers.** Disposing the surface stops and disposes the providers added to it. If a provider is used longer than the surface, add it with `options => options.OwnsProvider = false`.

**Layout custom data isn't deserialized anymore.** See [Layouts](#layouts).

## Surface

```csharp
await using RGBSurface surface = new(new SurfaceOptions { ClearAfterCommit = false }, loggerFactory);
```
Both arguments are optional.

| v3 | v4 |
|---|---|
| `surface.Load(provider, loadFilter, throwExceptions)` | `await surface.AddProviderAsync(provider)` or `surface.AddProvider(provider)`, see [Providers](#providers) |
| `provider.Initialize(); surface.Attach(provider.Devices);` | `await surface.AddProviderAsync(provider)` |
| `surface.Detach(devices)` | `await surface.RemoveProviderAsync(provider)`, or `surface.Detach(device)` for one device |
| `surface.RegisterUpdateTrigger(trigger)` | `surface.AddUpdateTrigger(trigger)` (starts it), or `surface.StartUpdating(fps)` |
| `surface.UnregisterUpdateTrigger(trigger)` | `surface.RemoveUpdateTrigger(trigger)` |
| `surface.Update(flushLeds: true)` | `surface.Update(UpdateFlags.FlushLeds)` |
| `surface.Attach(ledGroup)` / `surface.Detach(ledGroup)` | `ledGroup.Attach(surface)` / `ledGroup.Detach()` |
| `surface.Exception` | logged; renderers that throw raise `surface.RendererFailed` |
| `surface.SurfaceLayoutChanged` | `surface.DevicesChanged` (devices added and removed) and `surface.LayoutChanged` (devices moved, resized, LEDs changed) |
| `surface.Updating` / `surface.Updated` with `UpdatingEventArgs` | same events, `EventHandler<SurfaceUpdateEventArgs>` |
| `args.DeltaTime` (seconds) | `e.Time.Delta` (`TimeSpan`), also `e.Time.Total` and `e.Time.FrameNumber` |
| `args.CustomData` | `e.Flags` |
| `surface.Devices` (`IReadOnlyList`) | `ImmutableArray<IRGBDevice>`, so `.Length` instead of `.Count` |
| `surface.Leds` (`IEnumerable<Led>`) | `SurfaceLeds`, enumerates without allocating, LINQ still works |

The events of the v3 surface used their own delegates with only the event args (`surface.Updating += args => …`). The events of the v4 surface are `EventHandler<T>`:
```csharp
// v3
surface.Updating += args => Animate(args.DeltaTime);

// v4
surface.Updating += (_, e) => Animate(e.Time.Delta.TotalSeconds);
```

`surface.Update()` renders the frame on the calling thread, like before, and hands it to the devices, which are written by the update loops of their providers. It throws if it's called from inside a frame, like from a renderer or the `Updating` event.

`DevicesChanged` and `LayoutChanged` can be posted to your UI thread with `SurfaceOptions.EventContext`. All other events are raised on the thread making the change.

## Providers

### Creating and starting
Providers are created with `new` and their options. Everything that was a static property or a property of the singleton is in the options now:
```csharp
// v3
CorsairDeviceProvider.ExclusiveAccess = true;
CorsairDeviceProvider.PossibleX64NativePaths.Add("sdk/iCUESDK.x64_2019.dll");
surface.Load(CorsairDeviceProvider.Instance, RGBDeviceType.Keyboard | RGBDeviceType.Mouse);

// v4
CorsairDeviceProvider provider = new(new CorsairDeviceProviderOptions
{
    ExclusiveAccess = true,
    LibrarySearchPaths = ["sdk"],
    DeviceTypes = RGBDeviceType.Keyboard | RGBDeviceType.Mouse
}, loggerFactory);

await surface.AddProviderAsync(provider);
```
The options are copied when the provider is created, changing them later has no effect. Invalid options throw right there.

| v3 | v4 |
|---|---|
| `XDeviceProvider.Instance` | `new XDeviceProvider(options, loggerFactory)` |
| `Initialize(loadFilter)` | `RGBDeviceProviderOptions.DeviceTypes`, or `DeviceFilter` for a filter of your own |
| `Initialize(throwExceptions: true)` | the `ProviderStartResult`, see [Errors](#errors) |
| `PossibleX64NativePaths`, `PossibleX86NativePaths` (Wooting: `…Windows`, `PossibleNativePathsLinux`, `PossibleNativePathsMacOS`) | `NativeSdkProviderOptions.LibrarySearchPaths`: files or directories, tried before the default locations |
| `AddDeviceDefinition(definition)`, `DeviceDefinitions.Add(definition)` | `options.DeviceDefinitions` |
| `IsInitialized` | `provider.State` |
| `UpdateTriggers`, the update rate limit of a provider | `RGBDeviceProviderOptions.MinUpdateInterval`, or `device.MinUpdateInterval` per device |
| `provider.Dispose()` | the surface disposes it, or `await provider.DisposeAsync()` |

`AddProviderAsync` waits until the provider found its devices for the first time. `surface.AddProvider(provider)` does the same synchronously, for code that can't await (not from an event handler of a provider or device). A provider can also be started without a surface with `await provider.StartAsync()`.

A surface doesn't take two providers with the same name. Providers that can run more than once (like OpenRGB or Debug) have a `Name` in their options for that.

### Errors
v3 caught exceptions and raised the `Exception` event, or threw them with `throwExceptions`. v4 reports problems in the result of the start, in `provider.Problem` and in the log:
```csharp
ProviderStartResult result = await surface.AddProviderAsync(new CorsairDeviceProvider());
if (result.State != ProviderState.Ready)
    foreach (ProviderProblem problem in result.Problems)
        Console.WriteLine($"{problem.Kind}: {problem.Message}");
```
`ProviderProblemKind` tells what went wrong: `SdkNotFound`, `ServiceUnavailable` (like iCUE not running), `AccessDenied`, `DeviceFailed`, `Timeout`, `InvalidConfiguration` or `Other`.

A provider that can't connect yet doesn't fail. It stays added, keeps trying in the background (`RGBDeviceProviderOptions.SessionRetry`) and attaches its devices once it is connected. `StartTimeout` sets how long the start waits for that. `provider.StateChanged` tells when the state changes.

An invalid device definition (like a DMX-device with a bad host name) only skips that device, it's reported as `InvalidConfiguration` and the other devices are loaded. `options.GetProblems()` checks the options without creating the provider, for example to show the problems in a settings dialog.

### Hot-plug
Devices are found while the provider runs: from events of the SDK, when USB-devices are plugged in or out, or by polling. The details are in the README of each provider, the timing is set in `RGBDeviceProviderOptions.Watch`.

```csharp
surface.DevicesChanged += (_, e) =>
{
    foreach (IRGBDevice device in e.Added) { ... }
    foreach (IRGBDevice device in e.Removed) { ... }
};

provider.DeviceConnectionChanged += (_, e) => Console.WriteLine($"{e.Device.DeviceInfo.DeviceName}: {e.NewState} ({e.Reason})");
```

An unplugged device isn't removed. It's `Disconnected` and keeps its position, LEDs and color corrections, and the same object is used again once the hardware returns. `Watch.RemoveAfter` removes devices that stay away for that long. `provider.RequestRescan()` looks for devices right away.

`DevicesChangedEventArgs` has the lists `Added` and `Removed`, v3 had one `Device` and an `Action`.

`ProviderAttachOptions` control what the surface does with the devices of a provider:
```csharp
await surface.AddProviderAsync(provider, options =>
{
    options.Filter = device => device.DeviceInfo.DeviceType != RGBDeviceType.Mousepad;
    options.DeviceAdding = device => device.Location = savedPositions.GetValueOrDefault(device.Id);
    options.OwnsProvider = false;
});
```
`DeviceAdding` runs before a device is attached, also for devices plugged in later, which is the place to restore a saved position or apply a layout.

### Giving the control back
New in v4: `await provider.ReleaseControlAsync()` hands the devices back to the software of the vendor (or another app), `await provider.ResumeControlAsync()` takes them again. `provider.SupportsControlHandoff` tells if a provider can do that.

### Device definitions of HID-providers
Razer, Logitech, SteelSeries, PicoPi and PlayStation find devices by their USB ids. The static `DeviceDefinitions` (`HIDLoader<TLed, TData>`) are replaced by `HidDeviceDefinitions<TData>` in the options. The known devices are built in, additional ones are added in code or loaded from JSON files:
```csharp
// v3
RazerDeviceProvider.DeviceDefinitions.Add(0x1234, RGBDeviceType.Mouse, "New Mouse", LedMappings.Mouse, RazerEndpointType.Mouse);

// v4
RazerDeviceProviderOptions options = new() { DeviceDefinitions = RazerDeviceDefinitions.Default.With(RazerDeviceDefinitions.Load("my-devices.json")) };
await surface.AddProviderAsync(new RazerDeviceProvider(options));
```
The file format is in the README of each provider.

## Devices

| v3 | v4 |
|---|---|
| `foreach (Led led in device)` | `foreach (Led led in device.Leds)` |
| `device[LedId.Keyboard_A]` | `device.Leds[LedId.Keyboard_A]` (`null` if missing) or `device.Leds.TryGet(…)` |
| `device[point]` | `device.Leds.At(point)` |
| `device[rectangle, 0.5]` | `device.Leds.Intersecting(rectangle, 0.5f)` |
| `device.AddLed(…)` / `device.RemoveLed(…)` | `device.ConfigureLeds(leds => leds.Add(…) / leds.Remove(…))` |
| `device.Update(flushLeds: true)` | `device.RequestFlush()` |
| `device.DeviceInfo.LayoutMetadata` | `device.LayoutMetadata` |
| `device.ColorCorrections` (`IList`) | `ColorCorrectionCollection` with `Add`, `Remove`, `Clear` |
| `IColorCorrection.ApplyTo(ref Color color)` | `Apply(in ColorCorrectionContext context, Span<Color> colors)`, all LEDs of the device at once |
| `IPlaceable` events (`LocationChanged`, `SizeChanged`, …) | `PropertyChanged` of the device |
| `IKeyboard`, `IMouse`, … | `device.DeviceInfo.DeviceType`, or `device.DeviceInfo is IKeyboardDeviceInfo` for the layout of a keyboard |
| `surface.GetDevices<IKeyboard>()` | `surface.GetDevices(RGBDeviceType.Keyboard)` |
| `device.Dispose()` | the provider owns its devices |

`Location`, `Rotation`, `Scale` and `Size` of a device are set like before.

Most providers have one device class now instead of one per device type: `CorsairKeyboardRGBDevice`, `CorsairMouseRGBDevice`, … are all `CorsairRGBDevice`. That applies to Asus, Cooler Master, Corsair, Corsair Legacy, DMX (`E131RGBDevice`), MSI, OpenRGB (`OpenRGBDevice`), WS281X (`WS281XRGBDevice`) and Wooting. Razer and Logitech keep theirs. Check `DeviceInfo.DeviceType` instead of the class.

New on every device:
- `device.Id` is a `DeviceId` (`"Provider:HardwareKey"`) meant to store settings and layouts per device. It's a JSON-serializable value. How stable it is across replugs and reboots depends on what the provider can read from the device.
- `device.ConnectionState` (`Connected`, `Disconnected`, `Suspended` while the control is released, `Removed`) and the `ConnectionChanged` event.
- `device.Provider`, the provider the device belongs to.
- `device.Submit(colors)` sets the colors of all LEDs at once, in the order of `device.Leds`.
- `device.FrameCommitted` is raised with the colors sent to the device, for previews.
- `device.LedsChanged` when LEDs are added or removed.

## LEDs

| v3 | v4 |
|---|---|
| `led.Location = …`, `led.Size = …` | `device.ConfigureLeds(leds => leds.Place(led, location, size))` |
| `led.RequestedColor` | `led.Color` |
| `led.Color` (getter, the current color) | `led.Output` |
| `led.IsDirty` | removed |
| `led.CustomData` (the key of the LED in the SDK) | `device.TryGetHardwareKey(led.Id, out object? key)` |
| `(Color)led`, `(Rectangle)led` | `led.Color`, `led.Boundary` |

LEDs are no `Placeable` anymore. Their position, size and shape are changed through the device, which updates the boundary of the device and raises `LayoutChanged` once for all changes:
```csharp
device.ConfigureLeds(leds =>
{
    leds.Place(leds[LedId.Keyboard_Escape]!, new Point(0, 0), new Size(19, 19));
    leds.Remove(LedId.Keyboard_Custom1);
    leds.SetDeviceSize(new Size(440, 150));
});
```
`led.Index` is the position of the LED in `device.Leds`, the same order as for `device.Submit`.

## Colors

`Color` is still a struct of four floats from 0 to 1, but the constructors and helpers changed:

| v3 | v4 |
|---|---|
| `new Color(255, 0, 0)`, `new Color(255, 255, 0, 0)` (ints) | `Color.FromRgb(255, 0, 0)`, `Color.FromArgb(255, 255, 0, 0)` |
| `new Color(1f, 0f, 0f)` | `Color.FromScRgb(1, 0, 0)` or `new Color(1f, 1f, 0f, 0f)` (a, r, g, b) |
| `new Color(color)` | `color` (or `color.WithAlpha(…)`) |
| `(255, 0, 0)` tuple conversions | `Color.FromRgb(255, 0, 0)` |
| `color.Blend(other)`, `color + other` | `Color.Blend(color, other)` |
| `Color.Behavior` (`IColorBehavior`) | removed |
| `RGBColor.FromHexString("#FF0000")` | `Color.Parse("#FF0000")`, `Color.TryParse(…)` |
| `color.AsARGBHexString()` | `color.ToString()` |
| `color.GetR()`, `GetG()`, `GetB()`, `GetA()` | `color.R8`, `G8`, `B8`, `A8` |
| `color.GetRGBBytes()` | `color.R8`, `G8`, `B8`, `A8` |
| `color.SetA(…)`, `color.SetRGB(r: …)` | `color.WithAlpha(…)`, `color.WithRed(…)`, `WithGreen`, `WithBlue` (percentages from 0 to 1) |
| `color.AddRGB(…)`, `MultiplyRGB(…)` | `color.AddRgb(…)`, `MultiplyRgb(…)` |
| `HSVColor.Create(h, s, v)` | `Color.FromHsv(h, s, v)` |
| `color.GetHue()`, `GetHSV()` | `color.Hue`, `Saturation`, `Value`, `Hsv` |
| `color.SetHSV(hue: …)` | `color.WithHue(…)`, `WithSaturation(…)`, `WithValue(…)` |
| `color.AddHSV(…)`, `MultiplyHSV(…)` | `color.AddHsv(…)`, `MultiplyHsv(…)` |
| `HclColor`, `LabColor`, `XYZColor` | `Color.FromHcl/FromLab/FromXyz`, `color.Hcl/Lab/Xyz`, `WithHcl/WithLab/WithXyz`, `AddHcl/…`, `MultiplyHcl/…` |
| `SubtractX`, `DivideX`, `AddA`, `MultiplyA`, … | `AddX` with negative values, `MultiplyX` with the inverse, `WithAlpha(color.A * …)` |
| `hpphColor.ToColor()` (`HPPHExtensions`) | `Color.FromColor(hpphColor)`; the other way `color.ToColorBGRA()`, or `colors.ToColorBGRA(…)` for spans |
| `value.GetByteValueFromPercentage()` | `color.R8`, … (the float helpers are internal now) |

The int constructor `new Color(int a, int r, int g, int b)` still exists, but it's an error with a hint: in v3 it took bytes, which was easy to mix up with the percentages.

New: `Color.Lerp(from, to, t)`, `Color.Parse`, `IsCloseTo`, `WithAlpha`, and `Multiply`/`MultiplyAlpha` on spans of colors.

## Update triggers

| v3 | v4 |
|---|---|
| `new TimerUpdateTrigger()` | `surface.StartUpdating(30)`, or `TimerUpdateTrigger.FromRate(30)` added with `AddUpdateTrigger` |
| `trigger.UpdateFrequency = 1.0 / 60` | `trigger.Interval = TimeSpan.FromSeconds(1.0 / 60)`, or `surface.StartUpdating(60)` again |
| `trigger.LastUpdateTime` | `trigger.LastFrameDuration` |
| `ManualUpdateTrigger.TriggerUpdate()` | `trigger.Request()` |
| `new CustomUpdateData(("flushLeds", true))` | `trigger.Request(UpdateFlags.FlushLeds)` |
| `TimerHelper.UseHighResolutionTimers` | removed, the timer uses a high resolution timer on its own |
| `DeviceUpdateTrigger` | removed, every provider has its own update loops |

If a frame takes longer than the interval, the timer skips the frames it fell behind and counts them in `trigger.SkippedFrames`.

An own trigger implements `IUpdateTrigger` and raises `UpdateRequested` whenever the surface should update. `AbstractUpdateTrigger` is gone.

## Rendering

Everything here is in the package and namespace `RGB.NET.Rendering`.

### Groups

| v3 | v4 |
|---|---|
| `ILedGroup`, `AbstractLedGroup` | `LedGroup` |
| `new ListLedGroup(surface, surface.Leds)` | `new SurfaceLedGroup(surface)` |
| `new ListLedGroup(surface, leds)` | `new ListLedGroup(surface, leds)` |
| `group.AddLed(…)`, `AddLeds(…)`, `MergeLeds(other)` | `group.Add(led)`, `group.Add(leds)`, `group.Add(other.Leds)` |
| `group.RemoveLed(…)`, `RemoveLeds(…)` | `group.Remove(…)` |
| `group.ContainsLed(led)` | `group.Contains(led)` |
| `foreach (Led led in group)`, `group.ToList()` | `group.Leds` |
| `surface.Attach(group)`, `group.Detach()` | `group.Attach(surface)`, `group.Detach()` |
| `new RectangleLedGroup(surface, rectangle, minOverlayPercentage: 0.5)` | `new RectangleLedGroup(surface, rectangle, minOverlap: 0.5f)` |
| `ILedGroupDecorator` | removed |

A group created with a surface is attached right away, like before. New are `group.Opacity`, `group.IsEnabled` and `group.BlendMode` (`Normal`, `Replace`, `Add`, `Multiply`, `Screen`, `Lighten`, `Darken`), which sets how a group is mixed into the groups below it. `ZIndex` works like before.

### Brushes

| v3 | v4 |
|---|---|
| `AbstractBrush` | `Brush` |
| `brush.CalculationMode` | `brush.Mode` (`RenderMode.Relative` or `Absolute`, like before) |
| `GetColorAtPoint(Rectangle rectangle, RenderTarget renderTarget)` | `RenderCore(in BrushContext context, ReadOnlySpan<RenderTarget> targets, Span<Color> results)` |
| `(Color)solidColorBrush`, `(SolidColorBrush)color` | `brush.Color`, `new SolidColorBrush(color)` |

A brush of your own gets all LEDs of the group at once and fills one color per LED:
```csharp
public sealed class HalfBrush(Color left, Color right) : Brush
{
    protected override void RenderCore(in BrushContext context, ReadOnlySpan<RenderTarget> targets, Span<Color> results)
    {
        float middle = context.Area.Center.X;
        for (int i = 0; i < targets.Length; i++)
            results[i] = targets[i].Center.X < middle ? left : right;
    }
}
```
`context.Area` is the area the brush covers: the LEDs of the group for `RenderMode.Relative`, the surface for `RenderMode.Absolute`. The targets are in the same coordinates, `targets[i].Rectangle.NormalizeTo(context.Area)` gives the area of a LED from 0 to 1. `Brightness`, `Opacity` and the decorators are applied by the base class.

### Textures and gradients
Textures have no size anymore. They are sampled with areas normalized to the area of the brush, where (0, 0, 1, 1) is all of it. So the points of gradient textures are normalized too:
```csharp
// v3
new LinearGradientTexture(new Size(100, 100), gradient, new Point(0, 50), new Point(100, 50));
new ConicalGradientTexture(new Size(10, 10), rainbow);

// v4
new LinearGradientTexture(gradient, new Point(0, 0.5f), new Point(1, 0.5f));
new ConicalGradientTexture(rainbow);
```

| v3 | v4 |
|---|---|
| `AbstractGradientTexture` | `GradientTexture` |
| `ITexture`: `this[Point]`, `this[Rectangle]`, `Size` | `ITexture`: `Sample(in Rectangle normalizedArea)` (and a batched `Sample` for spans) |
| `BytePixelTexture`, `FloatPixelTexture`, `ColorFormat` | `ImageTexture` with an HPPH image (`Image<ColorRGB>`, `Image<ColorBGR>`, …), or a `PixelTexture<T>` of your own |
| `PixelTexture<T>.GetColor(ReadOnlySpan<T> pixel)`, `DataPerPixel` | `GetColor(T pixel)`, one `T` per pixel |
| `ISampler<T>.Sample(SamplerInfo<T> info, Span<T> pixelData)` | `T Sample(SamplerInfo<T> info)` |
| `AverageByteSampler`, `AverageFloatSampler` | `AverageColorSampler` (for `Color`), or an `ISampler<T>` of your own |
| `AbstractGradient` | `Gradient`, `GradientStops` and `WrapGradient` are on `LinearGradient` |
| `GradientHelper` | removed |

`PixelTexture` draws an array of `Color`s. `ImageTexture` is the fast way for image data and screen captures, a `PixelTexture<T>` is the easy way for pixel data of your own.

New: `NoiseTexture` with `PerlinNoise` or `ValueNoise`.

### Decorators
Decorators are moved forward by the frames of the surface they are drawn on, so they don't need the surface anymore:

| v3 | v4 |
|---|---|
| `new MoveGradientDecorator(surface, speed, direction: false)` | `new MoveGradientDecorator(-speed)` |
| `new FlashDecorator(surface, updateIfDisabled)` | `new FlashDecorator(advanceIfDisabled)` |
| `AbstractDecorator` | `Decorator` |
| `AbstractUpdateAwareDecorator.Update(double deltaTime)` | `Decorator.AdvanceCore(in FrameTime time)`, `time.Delta` is a `TimeSpan` |
| `IBrushDecorator.ManipulateColor(Rectangle, RenderTarget, ref Color)` | `Apply(in BrushContext context, ReadOnlySpan<RenderTarget> targets, Span<Color> colors)` |
| `decoratable.Decorators` (`IReadOnlyList`) | `ImmutableArray` |

A decorator is moved once per frame, even if it is used by several brushes or gradients.

### Without RGB.NET.Rendering
Apps that set the colors themselves don't need RGB.NET.Rendering. A renderer is called once per frame and writes the colors of the devices directly:
```csharp
public sealed class RedRenderer : ISurfaceRenderer
{
    public int Order => 0;

    public void Render(in FrameContext context)
    {
        foreach (IRGBDevice device in context.Devices)
            context.GetColors(device).Fill(Color.FromRgb(255, 0, 0));
    }
}

surface.AddRenderer(new RedRenderer());
```
That replaces setting `led.Color` in the `Updating` event of v3. Setting `led.Color` still works, from the update thread or between frames.

## Layouts

Layouts are JSON files now, see the [README of RGB.NET.Layout](https://github.com/DarthAffe/RGB.NET/blob/master/RGB.NET.Layout/README.md) for the format. XML layouts still load, but they are deprecated: each file is logged once, and `Save` writes JSON. The `rgbnet-layout` tool converts them, files for different physical layouts like `Model-ANSI.xml` and `Model-ISO.xml` become one layout with variants:
```
dotnet tool install -g RGB.NET.Layout.Tool
rgbnet-layout convert "Layouts/Corsair/Keyboard/K70.xml"
```
The [layout editor](https://darthaffe.github.io/RGB.NET/) opens XML layouts too.

| v3 | v4 |
|---|---|
| `DeviceLayout.Load(path, customDeviceDataType, customLedDataType)` | `DeviceLayoutSerializer.Load(path)` or `TryLoad(…)` |
| `layout.Save(path)` | `DeviceLayoutSerializer.Save(layout, path)` |
| `layout.ApplyTo(device, createMissingLeds, removeExcessiveLeds)` | `layout.ApplyTo(device, new LayoutApplyOptions { CreateMissingLeds = …, RemoveExcessLeds = … })` |
| `IDeviceLayout`, `ILedLayout` | `DeviceLayout`, `LedLayout` (immutable, set with `init`) |
| `LedUnitWidth`, `LedUnitHeight` | `Unit` |
| `LedLayout.DescriptiveX`, … | removed, the values are calculated when the file is loaded |
| `device.DeviceInfo.LayoutMetadata` | `device.LayoutMetadata` |

Layouts are best applied through the surface, which also applies them to devices plugged in later:
```csharp
// Looks for Layouts/<Manufacturer>/<DeviceType>/<Model>.json, then .xml
await surface.AddProviderAsync(provider, options => options.UseLayouts(new FileSystemLayoutResolver("Layouts")));
```
The pattern of the path can be changed in the constructor of `FileSystemLayoutResolver`. A `DeviceIdLayoutResolver` sets the layout of a single device, a `CompositeLayoutResolver` combines several, and `ILayoutResolver` is a resolver of your own. Keyboards get the variant of their physical layout (ANSI, ISO, …) automatically.

**Custom data.** v3 deserialized the custom data of the device and the LEDs into the types you passed to `Load`. v4 doesn't: `layout.CustomData`, `device.LayoutMetadata` and `led.LayoutMetadata` are an `XElement` for XML layouts and a `JsonElement` for JSON layouts (the `data` property), so read them yourself. Images have their own properties in JSON layouts (`image` and `images` of the device and its LEDs), `rgbnet-layout convert` moves `DeviceImage` and `LogicalLayouts` from the custom data there.

## Notes per provider

The settings that were static or on the singleton are in the options of each provider, see [Creating and starting](#creating-and-starting). Besides that:

- **Asus**: No interop-dll anymore, the provider talks to the Aura SDK through source generated COM. The device classes are one `AsusRGBDevice`.
- **Cooler Master**: The device classes are one `CoolerMasterRGBDevice`.
- **Corsair**: `SessionStateChanged` and `SessionState` are replaced by `StateChanged` and `State` of the provider, `SessionDetails` stays. `ExclusiveAccess` and `ConnectionTimeout` are in the options. The device classes are one `CorsairRGBDevice`.
- **Corsair Legacy**: `LastError` is gone, errors are reported as problems and logged. The device classes are one `CorsairRGBDevice`.
- **Debug**: `AddFakeDeviceDefinition(layout)` is now `provider.SimulateArrive(layout, hardwareKey)`, and devices can be unplugged and fail on purpose for tests (see its README). The update action is replaced by `RecordWrites` and `GetWrites`.
- **DMX**: The definitions are in the options, `IDMXDeviceDefinition` is gone. The properties of `E131DMXDeviceDefinition` are `init`-only, `AddLed(id, red, green, blue)` is a shortcut for the usual three channels. The CID (`Cid`) and source name are set once in the options. The heartbeat is fixed at once per second.
- **Logitech**: The six definition lists (`PerKeyDeviceDefinitions`, `PerZoneWirelessDeviceDefinitions`, …) are `DeviceDefinitions` and `WirelessDeviceDefinitions` in the options, with `kind` deciding per-key, zones or per-device. `LogitechPhysicalKeyboardLayout` and `LogitechLogicalKeyboardLayout` are gone.
- **MSI**: `MysticLightException` moved to the namespace `RGB.NET.Devices.Msi`. The device classes are one `MsiRGBDevice`.
- **Novation**: The provider has a public constructor now.
- **OpenRGB**: No dependency on OpenRGB.NET anymore. `DeviceDefinitions` is `Servers` in the options, an `OpenRGBServerDefinition` takes the host, port and an optional key, which is part of the ids of its devices. `PerZoneDeviceFlag` is `PerZoneDeviceTypes`, `ForceAddAllDevices` is `IncludeDevicesWithoutDirectMode`. The device classes are one `OpenRGBDevice`.
- **PicoPi**: Needs firmware v2, a Pico with firmware v1 is logged and skipped. `UpdateMode` moved to the namespace `RGB.NET.Devices.PicoPi`, its values are `Auto`, `Hid` and `Bulk`. `PicoPiSDK` is gone, the channels are configured on the [configuration page](https://darthaffe.github.io/RGB.NET-PicoPi/).
- **Razer**: The definitions are JSON (see [Device definitions](#device-definitions-of-hid-providers)). Devices that aren't defined are detected by their LampArray or product id, see `RazerDeviceProviderOptions.Detection`.
- **SteelSeries**: The definitions are JSON. `CorePropsPath` sets where the address of the GameSense server is read from.
- **WLED**: The definitions are in the options, `IWledDeviceDefinition` is gone. The colors are sent with DDP now, which needs WLED 0.11.0 or newer. `WledAPI` and `WledInfo` are internal.
- **WS281X**: Flash the sketch that comes with RGB.NET 4, an Arduino with the old sketch is logged and not used. The baud rate is 500000 now (v3: 115200), on both sides. The Bitwizard and NodeMCU controllers are gone, use WLED for ESP8266 and ESP32. `ISerialConnection` is gone. The channels are one `WS281XRGBDevice` each.
- **Wooting**: `WootingGrpcDeviceProvider` moved to the namespace `RGB.NET.Devices.Wooting`. Both providers control the same keyboards, use one of them. The device classes are one `WootingRGBDevice`.

## Your own providers, devices and update queues

The provider base was rewritten to support hot-plug, reconnects and handing the control back. A provider of v3 has to be ported, the concepts map like this:

| v3 | v4 (namespace `RGB.NET.Core.Provider`) |
|---|---|
| `AbstractRGBDeviceProvider` | `RGBDeviceProvider<TOptions, TDescriptor>`, `NativeSdkDeviceProvider<TOptions, TDescriptor>` for native SDKs |
| static settings | an options class deriving from `RGBDeviceProviderOptions` (or `NativeSdkProviderOptions`) |
| `InitializeSDK()` | `ConnectSessionAsync` and `DisconnectSessionAsync` |
| `LoadDevices()` | `CreateWatcher()` reports what is connected as `DeviceDescriptor`s, `CreateDevice(descriptor)` creates a device for one |
| | `TryRebind(device, descriptor)` reuses a device that returns |
| `AbstractRGBDevice<TDeviceInfo>`, `AddLed` in the constructor | `RGBDevice<TDeviceInfo, TKey>`: `InitializeLeds(builder)` adds the LEDs, `TryResolveKey(LedId, out TKey)` maps them to the keys of the SDK |
| `Led.CustomData` as the key of the SDK | `TKey` |
| `UpdateQueue`, `UpdateQueue<TIdentifier, TData>` | `UpdateQueue<TKey>`: `Update(in UpdateBatch<TKey> batch)` returns an `UpdateResult` |
| `DeviceUpdateTrigger`, `GetUpdateTrigger()` | `DeviceUpdateLoop`, `GetUpdateLoop(group)` |
| `Throw(exception, isCritical)` | `UpdateResult.Retry`, `DeviceGone` or `SessionLost`, `ReportSessionLost()`, and the `Logger` |
| `HIDLoader<TLed, TData>` | `HidDeviceDefinitions<TData>` and `HidDeviceWatcher` (RGB.NET.HID) |
| `DeviceHelper.CreateDeviceName`, `IdGenerator` | `GetDeviceName(descriptor)`, `DeviceId` |
| `AbstractReferenceCounting` | removed |

Watchers for the common cases are part of Core (`StaticWatcher`, `EnumerateOnceWatcher`, `PollingWatcher`, `ChannelWatcher`) and of RGB.NET.HID (`HidDeviceWatcher`, `DeviceChangeWatcher`, see its README). The providers of this repository are the best examples: the Debug provider for the basics, WLED for a network device, Razer for a HID-device with a native SDK.

## Removed without replacement

- `IColorBehavior`, `DefaultColorBehavior` and `Color.Behavior`.
- `CustomUpdateData`, `ICustomUpdateData`, `CustomUpdateDataIndex` (use `UpdateFlags`).
- `RGBSurfaceException`, `DeviceProviderException`, `ExceptionEventArgs`.
- `Point.Invalid`, `Size.Invalid`. `Point`, `Size`, `Rectangle`, `Rotation` and `Scale` are record structs, use `with` instead of `RectangleExtensions.SetX`, `SetSize`, ….
- `ConversionHelper`, `TimerHelper`, `IdGenerator`, `DeviceHelper` and the float helpers (`GetByteValueFromPercentage`, `EqualsInTolerance`, …).
- The device type interfaces `IKeyboard`, `IMouse`, `ILedStripe`, … and the marker interfaces of the providers (`ICorsairRGBDevice`, …).
- `ILedGroupDecorator`, `GradientHelper`, `ColorFormat`.
