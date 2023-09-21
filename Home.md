## Modules required for module operation

Modules to install:
* Simpy : `python -m pip install simpy`
* Numpy : `python -m pip install numpy`
* Scipy : `python -m pip install scipy`

## How to use the package

### Create a resource
`new_resource()` function allows to create a simple resource.

**Required Attributes:**
* The attribute `capacity` is maximum number of entities that can be assigned to the resource at any given time.
* The attribute `average_service_time` is average service time of the resource.


