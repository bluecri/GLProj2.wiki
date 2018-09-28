# Render
## Render Process
####
 > #### > 1. normal object
#### > 2. skybox
#### > 3. particle
#### > 4. PostProcess
#### >    1. HDR
#### >    2. Bloom
#### >    3. FXAA
#### > 5. box(ui) draw
#### > 6. Text Draw

## Normal Object Draw
#### object draw to GBuffer(4 texture : position, color, normal, depth)
#### light 별 objects draw -> shadow mapping texture
#### Draw screen with above 5 textures(pos, col, normal, depth, shadow), + deferred light -> screen & bloom screen

***
## Skybox Draw
#### draw skybox with 6 texture
***

## Particle draw
#### draw particles in premade updated particles
***
#### PostProcess
###### HDR (mipmap)
###### Genereate Mipmap of screen
###### Get Pixel of 1x1 Mipmap
###### Make HDR Screen with pixel value
###### Reference : 
***
###### Bloom (do blooming)
###### blooming bloom texture n(9) times
###### Use Bloom Texture created after light pass
###### And Combine screen & bloom result
***
###### FXAA (Anti-aliasing)
###### Reference : 
***
#### box(ui) draw
***

