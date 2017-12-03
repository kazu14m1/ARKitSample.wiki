# 3D素材

* scn（SceneKit file format）は、deaファイルを用意して読み込ませる形が良さそう。
  * deaファイルは[Blender](https://www.blender.org/)で生成？

# 平面検知

```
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