## Render 순서
####
#### normal object
#### skybox
#### particle
#### PostProcess
###### HDR
###### Bloom
###### FXAA
#### box(ui) draw
#### Text Draw

## Normal Object Draw
#### object draw to GBuffer(4 texture : position, color, normal, depth)
#### light 별 objects draw -> shadow mapping texture
#### Draw screen with above 5 textures(pos, col, normal, depth, shadow), + deferred light

***
## Skybox Draw
#### draw skybox with 6 texture
***

## Particle draw
#### draw particles in premade updated particles

#### PostProcess
###### HDR
###### Bloom
###### FXAA
#### box(ui) draw

## Pros
> ##### Game engine 사용 경험 (singletone, Rigidbody, Mesh, collider, AC, cam, instance, coroutine..)
> ##### C# script
> ##### Unity 최적화 기법 (batching, fill rate, draw call, texture atlas, occlusion cull, baking...)
> ##### game programming에 사용되는 design pattern
> ##### Design pattern, Code 분리의 필요성
> ##### Voxel map generation with noise
***
####
## Cons
> ##### Unity 낮은 라이센스로 profiler를 사용 못함.
> ##### Main thread에서 non async File IO 진행.
> ##### Shadow가 나타나지 않는 버그. 새 프로젝트로 package 이전으로 해결하였으나 원인 못찾음.
> ##### git ignore bug
> ##### FSM을 사용하였으나 소량의 행동추가에도 코드 가독성이 떨어짐.
> ##### code 분리 미숙
> ##### 확실한 game engine loop 내부 이해 X
> ##### collsion, batching, shader, static-dynamic, shadow, lights.... graphics등 겉으로만 이해

