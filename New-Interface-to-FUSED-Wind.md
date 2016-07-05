proposal for new interface to fused wind

## 0. Basic Variables defined in YAML files:
The basic FUSED-Wind variables are defined in yaml files. They are automatically imported as python dictionaries. 

`./fusedwind/variables/flow.yaml`
```yaml
wind_speed:
  type: float
  low: 0.0
  high: 1000.0
  units: m/s
  desc: Streamwise wind speed scalar at a given time and position

wind_direction:
  type: float
  low: 0.0
  high: 360.0
  units: deg
  desc: Angular wind direction at a given time and position. 0 indicating north and 90 indicating west.

surface_roughness:
  type: float
  low: 0.0
  high: 1000.0
  units: m
  desc: The local surface roughness influencing the wind shear. Also called z_0.

turbulence_intensity:
  type: float
  low: 0.0
  high: 1.0
  desc: The turbulence intensity
```


## 1. Wrapping a pure python function
```python
@fused_func(
    inputs = [wind_speed, wind_direction],
    outputs = [power])
def my_silly_func(self, ws, wd):
    return ws**3.0 * sin(wd * pi/180.0)
```
returns the pure python function with some `inputs` and `outputs` list attached to it. It can then be added to a openmdao group with a simple command

```python
pb = Problem(root=Group())
pb.root.add('silly', FFuncComponent(my_silly_func), promotes=['*'])
```

## 2. Wrapping a pure python class method
```python
@fused_class(
    method = 'my_silly_func'
    inputs = [wind_speed, wind_direction],
    outputs = [power])
class MySillyClass(object):
    def my_silly_func(ws, wd):
        return ws**3.0 * sin(wd * pi/180.0)
```
returns a pure python class that can then be added to a Group using another function

```python
pb = Problem(root=Group())
pb.root.add('silly', FClassComponent(MySillyClass(some, inits)), promotes=['*'])
```

## 3. Backward compatibility
We offer backward compatibility for our old components. Its possible with a little bit of meta-class black magic under the hood. We can also get our good old vartrees functionality back while keeping the flat-dictionary approach of openMDAO 1.0.
 
```python
class MySillyOldStuff(FUSEDComponent):
   v1 = Float(2., iotype='in')
   v2 = VarTree(WhatEver, iotype='in')

   v3 = Float(iotype='out')

   def execute(self):
       self.v3 = self.v2.some.nested.stuff
```

```python
pb = Problem(root=Group())
pb.root.add('silly', MySillyOldStuff(), promotes=['*'])
```

the file defining FUSEDComponent will check if the version of openmdoa is `<=0.13` or `>=1.0` and choose accordingly which definitions to use. That means that Float, VarTree etc are also imported from FUSED-Wind files instead of OpenMDAO.