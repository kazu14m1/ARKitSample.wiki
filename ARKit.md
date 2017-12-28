# 3D素材

* scn（SceneKit file format）は、deaファイルを用意して読み込ませる形が良さそう。
  * deaファイルは[Blender](https://www.blender.org/)で生成？

# オブジェクトの設置

* 単純なオブジェクトの配置は可能だが、端末の傾きなどにより最初見えないことがあるのでジャイロセンサとかの値をもとに出すとかすることになりそう。

```swift
    @IBOutlet var sceneView: ARSCNView!
    
    override func viewDidLoad() {
        super.viewDidLoad()        
        sceneView.scene = SCNScene(named: "ship.scn", inDirectory: "models.scnassets/ship")!
    }
    
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        sceneView.session.run(ARWorldTrackingConfiguration())
    }
    
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        sceneView.session.pause()
    }
```

# 平面検知

```swift
    func renderer(_ renderer: SCNSceneRenderer, didAdd node: SCNNode, for anchor: ARAnchor) {
        guard let planeAnchor = anchor as? ARPlaneAnchor else {return}
        planeAnchor.addPlaneNode(on: node, color: UIColor.arBlue.withAlphaComponent(0.5))
    }
    
    func renderer(_ renderer: SCNSceneRenderer, didUpdate node: SCNNode, for anchor: ARAnchor) {
        guard let planeAnchor = anchor as? ARPlaneAnchor else {return}
        planeAnchor.updatePlaneNode(on: node)
    }
```

# NodeへのObjectの設置

* 検知した平面に対しては、３Dオブジェクトを設置することが可能

```swift
        guard let planeAnchor = anchor as? ARPlaneAnchor else {fatalError()}
        planeAnchor.addPlaneNode(on: node, color: UIColor.arBlue.withAlphaComponent(0.5))

        let virtualNode = VirtualObjectNode()   // オブジェクト（SCNScene）を追加したのNodeを返す
        DispatchQueue.main.async(execute: {
            node.addChildNode(virtualNode)
        })
```


# 当たり判定

```swift
    // 画面のタッチを取得
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        guard let touch = touches.first else {return}
        let pos = touch.location(in: sceneView)

        guard let anchors = sceneView.session.currentFrame?.anchors else {return false}

        let hitTestOptions = [SCNHitTestOption: Any]()
        let results: [SCNHitTestResult] = sceneView.hitTest(pos, options: hitTestOptions)

        for anchor in anchors {
            // 各Nodeを取得
            guard let node = sceneView.node(for: anchor) else {continue}
            
            for child in node.childNodes {
                guard let virtualNode = child as? VirtualObjectNode else {continue}
                for result in results {
                    for virtualChild in virtualNode.childNodes {
                        guard virtualChild == result.node else {continue}
                        // nodeに対して何かやる。
                        virtualNode.xxx()
                        break;
                    }
                }
            }
        }
    }
```

# 長さ測定

当たり判定をした場所にたいして、カメラからの距離。NodeとNodeの距離を測ることができる

```swift
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        guard let touch = touches.first else {return}
        let pos = touch.location(in: sceneView)
        
        if let endNode = endNode {
            endNode.removeFromParentNode()
            lineNode?.removeFromParentNode()
        }
        
        hitTest(pos)
    }

    private func hitTest(_ pos: CGPoint) {
        // SCNHitTestResultを取り出す
        let results = sceneView.hitTest(pos, types: [.existingPlane])
        guard let result = results.first else {return}
        // result.distanceとかやるとカメラからの距離
        let hitPos = result.worldTransform.position()
        
        if let startNode = startNode {
            endNode = putSphere(at: hitPos, color: UIColor.green)
            guard let endNode = endNode else {fatalError()}
            
            let distance = (endNode.position - startNode.position).length()
            print("distance: \(distance) [m]")
        } else {
            let node = SCNNode.init()
            sceneView.scene.rootNode.addChildNode(node)
            node.position = pos
            startNode = node
        }
    }
```

# CoreMLとの併用

- CoreMLは学習済みモデルをプロジェクトの`mlmodels`以下に配置する必要がある
  - `xxx.mlmodel`を置くと`xxx.swift`が自動生成されて参照できるようになる
- 学習済みモデルは [こちら](https://developer.apple.com/machine-learning/)から
  - [CoreML Tool](https://pypi.python.org/pypi/coremltools):python
  - [TensorFlowからのCoreML Converter](https://github.com/tf-coreml/tf-coreml)


## 使い方

`VNCoreMLModel`を保持するオブジェクトを宣言
```swift
private var model: VNCoreMLModel!
```

`VNCoreMLRequest`に対して、学習済みデータをセットした`VNCoreMLModel`と、計算処理が完了した後に実行される`VNRequestCompletionHandler`型のハンドラを渡す。  
↓の例は`request.results`の中から、第一候補を表示する
```swift
model = try! VNCoreMLModel(for: Inceptionv3().model)
let coremlRequest = VNCoreMLRequest(model: model, completionHandler: { (request, error) in
    guard let observations = request.results as? [VNClassificationObservation] else { fatalError() }
    guard let best = observations.first else { fatalError() }

    DispatchQueue.main.async {
        self.xxxLabel.text = "Classification: \"\(best.identifier)\" Confidence: \(best.confidence)"
    }
})
```

利用するには、画像を指定し、`VNImageRequestHandler`に渡し、`handler`に対して、上記で作成した`VNCoreMLRequest`を渡すことで画像認識を行う。
```
// SceneViewの現在のFrameから画像を取り出す
guard let imageBuffer = self.sceneView.session.currentFrame?.capturedImage else {return}

// 取り出した画像をVNImageRequestHandlerに入れる
let handler = VNImageRequestHandler(cvPixelBuffer: imageBuffer)
do {
    // 上記のcoremlRequestを入れて
    try handler.perform([coremlRequest])
} catch {
    print(error)
}
```

- 参考
  - https://tech.recruit-mp.co.jp/mobile/ios-11-vision-framework/
  - https://developer.apple.com/documentation/vision/vnimagerequesthandler
  - https://qiita.com/shu223/items/e200e379e34629018dca

# 参考

- https://developer.apple.com/documentation/coreml
- http://d.hatena.ne.jp/shu223/20170920/1505870294

# おまけ

## Vision Framework

* 顔認識ができたり、文字認識ができたり、QRコード認識ができたり、オブジェクトトラッキングができたりするっぽい

### 顔認識サンプル

```swift
import Vision

// 顔認識してほしい画像を指定
private let originalImage = UIImage(named: "xxxxxx")
 
func faceDetection() {
    // 顔認識のリクエスト
    let request = VNDetectFaceRectanglesRequest { (request, error) in
        // 認識された結果がobservationに入ってくる
        for observation in request.results as! [VNFaceObservation] {
            print(observation)
        }
    }
 
    // originalImage: CGImageにして
    if let cgImage = self.originalImage?.cgImage {
        // RequestHandlerを生成
        let handler = VNImageRequestHandler(cgImage: cgImage, options: [:])
        // RequestHandlerにVNDetectFaceRectanglesRequestを渡す
        try? handler.perform([request])
    }
}
```

## Vision & CoreML

* Vision FrameworkとCoreMLの組み合わせで画像認識ができたりする。上記ソースコードでいうと、`VNDetectFaceRectanglesRequest`の代わりに、`VNCoreMLRequest`を生成する。

```swift
let request: VNCoreMLRequest = {
    do {
        let model = try VNCoreMLModel(for: {CoreML　Model}().model)
        return VNCoreMLRequest(model: model, completionHandler: self.handleClassification)
    } catch {
        fatalError("can't load Vision ML model: \(error)")
    }
}()
```

## 参考

- https://developer.apple.com/documentation/vision
- https://dev.classmethod.jp/smartphone/iphone/ios-11-vision/