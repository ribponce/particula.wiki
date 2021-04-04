# Falloff from points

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

![falloff-from-points](https://user-images.githubusercontent.com/81909946/113508684-a8188180-9551-11eb-84bf-bc4a3d51817e.gif)
![falloff-from-particles](https://user-images.githubusercontent.com/81909946/113508638-71426b80-9551-11eb-8505-bc7f48d15560.gif)

Nice thing is that particles are also points, so we can implement some sort of decay when using them as source. We simply divide a particle life attribute by its age and multiply it by the falloff (both of those attributes are created when simulating particles on a pop/dop network).

```c#
float decay = point(1, "life", i)/point(1, "age", i) * 0.1;
accum = max(falloff*decay, accum);
```

The same principle is applied to ‘activate’ particles from a grain simulation. Just as an example that multiple simple setups always end up coming together to achieve bigger and better results. Check out the scene file below for further details, but in a nutshell, after caching the first frame of the grain simulation (given that we only create points at the first frame), we create a separate particle system which spawns a few points. We then use those points to create a falloff when getting closer to the first-frame-cached points from the grain simulation. The attribute is then transferred back into the grain sim and sets the @stuck attribute to zero, basically releasing them to be influenced by forces inside the dop. In this case the color red is only mirroring the @active attribute we created, for visualisation purposes.

![grains-activ](https://user-images.githubusercontent.com/81909946/113508719-d1391200-9551-11eb-9340-53fc48764837.gif)

[Download simple falloff example scene file.](https://github.com/ribponce/particula/blob/0cdd5ae97782f3ac3bd5b01690185a399c6e6362/particula_falloff-from-points_SHARE.hipnc)
[Download grain particle activation scene file.](https://github.com/ribponce/particula/blob/6986c5b39e3b2ac71abe5acaa5dfada2f14eb5c7/particula_grain-particle-activation_SHARE.hiplc)

# Group/delete primitives by percentage

Append a Sort SOP before this to randomize the primitive numbers. Based on a slider, a certain percentage of your incoming primitives will get either deleted or grouped. By dividing the current primitive number by the total number of prims we basically order them in a range from 0 to 1. Quite simple but really handy. Run over primitives.

```c#
float del = (float)@primnum/@numprim;
if(del<ch("amount"))
{
removeprim(0, @primnum, 1); //use this line to delete the prims
//@group_del = 1; //or this to only group them
}
```

A more direct approach would be to invert the order of the operations, and declare the threshold variable from within the if statement.

```c#
if(@primnum<=(@numprim*ch("amount"))){
@group_del = 1;
}
```
