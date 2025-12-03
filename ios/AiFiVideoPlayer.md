# AiFiVideoPlayer
``Public class AiFiVideoPlayer extends``[`AVPlayer`](https://developer.apple.com/documentation/avfoundation/avplayer/) <br/><br/>
The AiFiStreaming Framework provides an optional way to implement a  video player connected to the AiFiStreaming framework.
No controls are connected to it but it can be controlled either with the ``AiFiAppFramework.shared.*`` calls or through the AiFiVideoPlayer like it would be AVPlayer.

Below in the summary will be displayed any extra added function extending from [AVPlayer](https://developer.apple.com/documentation/avfoundation/avplayer/)

## Example Usage
As an example this is an way to show the video player with SwiftUI
```Swift
struct CustomVideoPlayerView: UIViewRepresentable {
    var player: AiFiVideoPlayer
    
    class VideoView: UIView {
        override class var layerClass: AnyClass {
            AVPlayerLayer.self
        }
        
        var playerLayer: AVPlayerLayer {
            layer as! AVPlayerLayer
        }
    }
    
    func makeUIView(context: Context) -> UIView {
        let view = VideoView()
        view.backgroundColor = .black // Ensures there's a black background if the video has different aspect ratio
        view.playerLayer.player = player
        view.playerLayer.videoGravity = .resizeAspect // Changed to resizeAspect
        return view
    }

    
    func updateUIView(_ uiView: UIView, context: Context) {
        if let view = uiView as? VideoView {
            view.playerLayer.player = player
        }
    }
}
```


# Summary
| Function | |
| -------------- | --------------- |
| Void | ``Public func seek(toSeconds:Double)`` <br/> The correct way off seeking while using the AiFiVideoPlayer|
| Void | ``Public func replaceCurrentItem(url:URL)`` <br/> This function will correctly set the new source for the AiFiVideoPlayer|


## Public Function
### seek
The correct way off seeking while using the AiFiVideoPlayer
```Swift
Public func seek(toSeconds:Double)
```

| Parameters | |
| -------------- | --------------- |
| Double | toSecond: The target position in seconds. |


### replaceCurrentItem
This function will correctly set the new source for the AiFiVideoPlayer
```Swift
Public func replaceCurrentItem(url:URL)
```

| Parameter | |
| -------------- | --------------- |
| URL | url: The url to the target source. This can be local or online (even HLS) |

