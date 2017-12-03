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