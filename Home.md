Welcome to the JmeConverter wiki!

## Getting started
Download the latest version from the [releases](https://github.com/randomstack/JmeConverter/releases) page on GitHub.

Once downloaded, extract the archive and go to the /bin folder. In the /bin folder you find the `jmeconverter.bat` executable for Windows systems and the `jmeconverter` executable for Unix systems.

## Basic usage
For converting a jMonkeyEngine compatible model to the binary .j3o format, simply pass the model file as input parameter to the jmeconverter script:

```bash
$ ./jmeconverter ~/Downloads/cylinder.blend
```

The output of the command should be something similar to:
```
$ ./jmeconverter ~/Downloads/cylinder.blend 
JmeConverter v0.1.0
INFO  Loading ~/Downloads/cylinder.blend
WARN  There were problems with triangulating the faces of a mesh: Cylinder Unable to find two closest vertices while triangulating face.
INFO  Node(cylinder.blend)
INFO    - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO    - localTranslation: (0.0, 0.0, 0.0)
INFO    - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO    - localScale: (1.0, 1.0, 1.0)
INFO    Node(Scene)
INFO      - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO      - localTranslation: (0.0, 0.0, 0.0)
INFO      - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO      - localScale: (1.0, 1.0, 1.0)
INFO      Node(Cylinder)
INFO        - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO        - localTranslation: (0.0, 0.0, 0.0)
INFO        - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO        - localScale: (1.0, 1.0, 1.0)
INFO        Geometry(Cylinder1)
INFO          - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO          - localTranslation: (0.0, 0.0, 0.0)
INFO          - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO          - localScale: (1.0, 1.0, 1.0)
INFO            Material[name=null, def=Unshaded, tech=null]
INFO              Boolean BackfaceShadows : true
INFO              Float PointSize : 1.0
INFO              Vector4 Color : 0.2 0.2 0.2 1.0
INFO  Saving cylinder.blend (Node) to ~/Downloads/cylinder.j3o
```

This will create a file `cylinder.j3o` in the `~/Downloads` folder next to the original file.

**Note:** it's possible to supply multiple files to the `jmeconverter` executable. These files will be processed in sequence.

## Advanced usage
It's possible to make changes to the model before it's saved by supplying a `groovy` script. The JmeConverter utility will look for a groovy script in the same directory as the model. When the script is found, the script will be run against the loaded model.
eg. When the model `~/Downloads/cylinder.blend` is specified, the JmeConverter utility will look for a `~/Downloads/cylinder.groovy` script.

In the groovy script, you can access the Spatial of the model from the bindings.
```groovy
def model = binding.getVariable("model")
def spatial = model.spatial
```

### Example
The following groovy script adapts the name of the model:

`cylinder.groovy`:
```groovy
def model = binding.getVariable("model")
def spatial = model.spatial

spatial.name = "Test from groovy"
```

If we run the converter now, we get the following output:
```bash
$ ./jmeconverter ~/Downloads/cylinder.blend 
JmeConverter v0.1.0
INFO  Loading ~/Downloads/cylinder.blend
WARN  There were problems with triangulating the faces of a mesh: Cylinder Unable to find two closest vertices while triangulating face.
INFO  Running script ~/Downloads/cylinder.groovy
INFO  Node(Test from groovy)
INFO    - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO    - localTranslation: (0.0, 0.0, 0.0)
INFO    - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO    - localScale: (1.0, 1.0, 1.0)
INFO    Node(Scene)
INFO      - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO      - localTranslation: (0.0, 0.0, 0.0)
INFO      - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO      - localScale: (1.0, 1.0, 1.0)
INFO      Node(Cylinder)
INFO        - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO        - localTranslation: (0.0, 0.0, 0.0)
INFO        - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO        - localScale: (1.0, 1.0, 1.0)
INFO        Geometry(Cylinder1)
INFO          - worldBounds: BoundingBox [Center: (0.0, 0.0, 0.0)  xExtent: 1.0  yExtent: 1.0  zExtent: 1.0]
INFO          - localTranslation: (0.0, 0.0, 0.0)
INFO          - localRotation: (0.0, 0.0, 0.0, 1.0)
INFO          - localScale: (1.0, 1.0, 1.0)
INFO            Material[name=null, def=Unshaded, tech=null]
INFO              Boolean BackfaceShadows : true
INFO              Float PointSize : 1.0
INFO              Vector4 Color : 0.2 0.2 0.2 1.0
INFO  Saving Test from groovy (Node) to ~/Downloads/cylinder.j3o
```

In the output you notice that the script is invoked:
```bash
INFO  Running script ~/Downloads/cylinder.groovy
```

When the model is persisted at the end, we see that the name is changed by the script:
```bash
INFO  Saving Test from groovy (Node) to ~/Downloads/cylinder.j3o
```