## Entity & Object
![Imgur](https://i.imgur.com/fD2GHu3.png)
###
***
* #### Entity has RigidbodyComponent & bindedGameSession
* #### IGameObject inheritance Entity and has CollisionComponent & RenderObject
> #### Need only rigidbody, make class inheritancing entity (ex. Particle entity, Camera..)
> #### Need collision component and RenderObject, make class inheritancing IGameObject.(ex. LightGameObject, IPlane, IFieldItem…)
* #### Entities are managed by GameSession class.
* #### GameSession is managed by Scene class.
> #### Program can have many scenes. (ex. GameScene, MenuScene..) Input is propagated to top scene and updating the scnee with deltaTime also result from scene state.
