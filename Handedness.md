DirectX uses a left handed coordinate system. If you curl the fingers of your left hand from the X axis (right) to the Y axis (up) the thumb gives the direction of the Z axis and points into the screen.

This project depends on GlTF, which uses right handed coordinate system. As such a root transform is added to GlTF to convert from right hand to left hand coordinates. See 
```C++
Matrix RH2LH = Matrix
{
        Vector3{1.f, 0.f , 0.f},
	Vector3{0.f, 1.f , 0.f},
	Vector3{0.f, 0.f, -1.f}
};
```
