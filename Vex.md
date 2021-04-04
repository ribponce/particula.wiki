Falloff from points

Creating falloffs is useful in countless situations. The base for this snippet came from a presentation by Entagma, where they showcased a bunch of cool projects. Rebuilding setups and playing around with other people’s solutions are one of the best ways to learn. We run the code over points.

```c#
int pntcnt = npoints(1);
float accum = 0;
for(int i=0; i<pntcnt; i++)
{
    vector tarpos = point(1, "P", i);
    float dist = distance(tarpos, @P);
    float falloff = fit(dist, ch('start') , ch('end') , 1,0);
    accum = max(falloff, accum) ;
}
@Cd = set(accum, 0, accum/4);
```

![falloff-from-particles](https://user-images.githubusercontent.com/81909946/113508638-71426b80-9551-11eb-8505-bc7f48d15560.gif)
![falloff-from-points](https://user-images.githubusercontent.com/81909946/113508684-a8188180-9551-11eb-84bf-bc4a3d51817e.gif)

