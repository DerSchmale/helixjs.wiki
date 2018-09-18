# Introduction

The HCM file format is a small `JSON`-based way to define cube maps from `JPG`s or `PNG`s.

## No mip levels:

A cube map file without any custom mip files looks like this. It simply links to each face's file and defines that mips should not be loaded through the `loadMips` property.

```
{
    "version": "0.1.0",
    "files": {
        "negX": "skybox/negX.jpg",
        "posX": "skybox/posX.jpg",
        "negY": "skybox/negY.jpg",
        "posY": "skybox/posY.jpg",
        "negZ": "skybox/negZ.jpg",
        "posZ": "skybox/posZ.jpg"
    },
    "loadMips": false
}
```

## Custom mip levels:

If you want to upload custom mip-levels (comming for specular light probe maps):

```
{
    "version": "0.1.0",
    "files": {
        "negX": "specular/%m/negX.png",
        "posX": "specular/%m/posX.png",
        "negY": "specular/%m/negY.png",
        "posY": "specular/%m/posY.png",
        "negZ": "specular/%m/negZ.png",
        "posZ": "specular/%m/posZ.png"
    },
    "loadMips": true
}
```

Here, `loadMips` is `true` and the `files` fields look a bit different. They now contain an `%m` marker. %m is a place-holder for the mip index. So, for every mip level, there should be a folder: `specular/0/`, `specular/1/` etc, ... 0 is the largest mip-level (generally the original image).
