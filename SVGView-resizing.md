By default `SVGView` fills all available space the same way as [Color](https://developer.apple.com/documentation/swiftui/color) or [Rectangle](https://developer.apple.com/documentation/swiftui/rectangle) views do.

<img align="right" src="https://i.imgur.com/wI2Syl6.png" width="134" height="268">

```Swift
struct ContentView: View {

    let content = """
        <svg viewBox="0 0 10 10">
            <circle cx="5" cy="5" r="5" fill="blue"/>
        </svg>
    """

    var body: some View {
        SVGView(string: content)
    }

}
```

Every SVG file has build-in [aspect ration attribute](https://www.w3.org/TR/SVG11/coords.html#PreserveAspectRatioAttribute), which is by default equals to _aspect fit_. If you would like to change aspect ration, you need to change it in your SVG file. For example, use "xMidYMid slice" value to _aspect fill_.

<img align="right" src="https://i.imgur.com/K1edcXL.png" width="134" height="268">

```Swift
struct ContentView: View {

    let content = """
        <svg viewBox="0 0 10 10" preserveAspectRatio="xMidYMid slice">
            <circle cx="5" cy="5" r="5" fill="blue"/>
        </svg>
    """

    var body: some View {
        SVGView(string: content)
    }

}
```

If you'd like to specify a fixed size for your SVG art you need to use `frame` method:

<img align="right" src="https://i.imgur.com/v5rd1cf.png" width="134" height="268">

```Swift
struct ContentView: View {

    let content = """
        <svg viewBox="0 0 10 10">
            <circle cx="5" cy="5" r="5" fill="blue"/>
        </svg>
    """

    var body: some View {
        SVGView(string: content)
            .frame(width: 100, height: 100)
    }

}
```

Some SVG files can have default size by specifying width/height attributes. If you want to use this default size, just call `fixedSize` method on SVGView:

<img align="right" src="https://i.imgur.com/10zoYV8.png" width="134" height="268">

```Swift
struct ContentView: View {

    let content = """
        <svg width="200" height="200" viewBox="0 0 10 10">
            <circle cx="5" cy="5" r="5" fill="blue"/>
        </svg>
    """

    var body: some View {
        SVGView(string: content)
            .fixedSize()
    }

}
```
