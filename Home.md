Welcome to the vulkan-study wiki!

## Study 6 - Transforms

Axes and Suzanne are following the box:

![Study06-Transforms-follow](https://user-images.githubusercontent.com/6636020/203717954-b4f5d4bc-ea5f-4b1f-9324-1517ae452c27.gif)

GIF generated via following command: `ffmpeg -i '.\Videos\Captures\A Vulkan Study Application 2022-11-24 02-05-41.mp4' -filter_complex 'fps=24,scale=600:-1:flags=lanczos,split [o1] [o2];[o1] palettegen [p]; [o2] fifo [o3];[o3] [p] paletteuse' out.gif`

## Study5: Instancing. 50K monkeys

<img width="404" alt="Study05-instancing-50K_Monkeys-01" src="https://user-images.githubusercontent.com/6636020/203718226-d133245c-3720-45be-b57f-cbe43b04b7c8.png">

<img width="406" alt="Study05-instancing-50K_Monkeys-02" src="https://user-images.githubusercontent.com/6636020/203718210-5c2fda57-6c89-41a6-8818-609ca76ae646.png">

## Two studies superimposed

and analyzed in RenderDoc

<img width="1459" alt="RenderDoc-TwoStudies" src="https://user-images.githubusercontent.com/6636020/203718325-743ef13e-5acf-4888-9f69-920019cd83b0.png">

