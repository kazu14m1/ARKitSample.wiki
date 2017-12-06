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

# 長さ測定

# CoreMLとの併用

# 顔検出