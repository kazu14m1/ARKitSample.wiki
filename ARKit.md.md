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

# 顔検出