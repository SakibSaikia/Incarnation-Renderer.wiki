We want to use a projection matrix that uses an infinite far plane and reversed Z.

Here is the relevant part of the projection matrix.

![E944xaeNv4](https://user-images.githubusercontent.com/8186559/102537905-717d3080-4060-11eb-8608-56b99ad9b167.png)

Thus, the projection space depth g(z) is given by

![5teNCy6PLA](https://user-images.githubusercontent.com/8186559/102538120-c325bb00-4060-11eb-98c4-fc2b3ba1a813.png)

For reversed Z projection, where `n` is the near plane and `f` is the far plane

![wjuR8QSbLf](https://user-images.githubusercontent.com/8186559/102538801-9f16a980-4061-11eb-8755-f26f6820a6bc.png)

![RdXOKFzf2t](https://user-images.githubusercontent.com/8186559/102538851-b6559700-4061-11eb-8a8d-74afac06afba.png)

Solving, for A and B we get: A = 0 and B = n.

Using this in the original matrix, we get the modified projection matrix

![u0ob0ER3B9](https://user-images.githubusercontent.com/8186559/102539219-44318200-4062-11eb-8c85-09c69ebbacba.png)

The complete projection matrix in LH coordinates is given by

![ItUfZbzSG1](https://user-images.githubusercontent.com/8186559/102540058-5829b380-4063-11eb-906b-f723627388e0.png)

where `r` is the aspect ration and `alpha` is the vertical FOV.