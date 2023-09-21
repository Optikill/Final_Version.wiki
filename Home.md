## Modules required for module operation

Modules to install:
* Simpy : `python -m pip install simpy`
* Numpy : `python -m pip install numpy`
* Scipy : `python -m pip install scipy`

## How to use the package

### Create a resource
`new_resource()` function allows to create a simple resource. The first created resource will be number 1, the second will be number 2, and so on.

**Required Attributes:**
* The attribute `capacity` is maximum number of entities that can be assigned to the resource at any given time.
* The attribute `average_service_time` is average service time of the resource.

Example:

`new_resource(capacity=2, average_service_time=7.0)`

***

**Optional Attributes:**
* The attribute `defer_rate` is probability that an entity will be deferred from a task.
* The attribute `next_task_probability` is probability that an entity will select a given task (None == sequential selection).

Example:

`new_resource(capacity=2, average_service_time=7.0,next_task_probability=[0,0.3,0.7])`

* Resource #1 has a probability of 0 being the next resource, resource #2 has a probability of 0.3, and resource #3 has a probability of 0.7. 
* The sum of the probilities must be equal to 1.
* All resources created must have a probability.

`new_resource(capacity=2, average_service_time=7.0,next_task_probability=[0,0.3,0.7],defer_rate=0.6)`

* Same example but an entity has a probability of 0.6 to be deferred from a task. 

### Create a set of resources
`new_setofresource()` function allows to create a set of resources. sets of resource follow the simple resource count, so if two simple resources are created before the set, the set will be resource #3. 

**Required Attributes:**
* The attribute `capacity` is maximum number of entities that can be assigned to the resource at any given time.
* The attribute `listofresources` is a list of the resources that make up the set.

Example:

`new_setofresource([2,3],1)`
* resources 2 and 3 maked up the set.
* Capacity of the set is 1.

***

**Optional Attributes:**
* The attribute `defer_rate` is probability that an entity will be deferred from a task.
* The attribute `next_task_probability` is probability that an entity will select a given task (None == sequential selection).

Example:

`new_setofresource([2,3],1,next_task_probability=[0.8,0.2])`

* Resource #1 has a probability of 0.8 being the next resource and resource #2 has a probability of 0.2. 
* The sum of the probilities must be equal to 1.
* All resources created must have a probability.

`new_setofresource([2,3],1,next_task_probability=[0.8,0.2],defer_rate=0.4)`

* Same example but an entity has a probability of 0.4 to be deferred from a task. 

### Create a type of entity
`new_entity_type()` function to create a new entity type and add it to the EntityTypeDict. The first created entity will be number 1, the second will be number 2, and so on.

**Required Attribute:**
* The attribute `arrival_rate` is average number of entities that arrive per hour.

Example:

`new_entity_type(arrival_rate=10)`
* 10 entities will arrive on average per hour.
* No route is assigned to the entity, so it will traverse each resource in ascending order.

***

**Optional Attributes:**
* The attribute `assigned_route` is list of tasks entity is assigned to.
* The attribute `start_task` is the time when the task entity starts.
* The attribute `priority` is priority level of entity, the lower priority value is the higher priority.
* The attribute `start_delay` is the time delay before first arrival.
* The attribute `max_arrivals` is maximum number of arrivals for specific entity type.
* The attribute `max_tasks` is maximum number of tasks entity can complete before being deferred.
* The attribute `max_time` is maximum time entity will spend in system before exiting.
* The attribute `allow_repeats` is boolean indicating whether entity can repeat tasks.
* The attribute `show_log` is boolean indicating whether entity details should be displayed.
* The attribute `show_summary` is boolean indicating whether entity final summary should be displayed.

Example:

`new_entity_type(arrival_rate=5,assigned_route=[2,8,4])`
* entities will go through resources 2,8 and 4.
* 5 entities will arrive on average per hour.

`new_entity_type(arrival_rate=5,start_task=12.0,priority=8,max_arrivals=90,max_tasks=2,max_time=900)`
* task entity starts at 12 hour.
* Entities have 8 priority.
* the maximum number of arriving entities is 90.
* maximum number of tasks entity can complete before being deferred is 2.
* maximum time entity will spend in system before exiting is 900 hours.

### Run Simulation
`Run_Sim()` Function to run the simulation.

**Required Attributes:**
* `Simulation_time` is the Simulation Time in hour.
* `warm_up` is Warm-up period.
* `batch` is Number of Batch.
* `Confidence` is confidence interval for simulation statistics.

Example:

`Run_Sim(simulation_duration=200000.0,warm_up=3000,batch=13,Confidence=0.90)`

## Use cases
`simulation_duration =200000.0`

`NumberofBatch=13`

`new_resource(capacity=2, average_service_time=7.0,next_task_probability=[0,0.2,0.4,0.1,0.3])`

`new_resource(capacity=2, average_service_time=7.0)`

`new_resource(capacity=2, average_service_time=7.0)`

`new_resource(capacity=2, average_service_time=7.0)`

`new_resource(capacity=2, average_service_time=7.0)`

`new_setofresource([2,3],1)`

_Ressource's Creation_

`assigned_route2 = [1,2,3,4,5]  `

`assigned_route = [6]`

`new_entity_type(arrival_rate=10,show_summary=False,assigned_route=assigned_route2)`

`new_entity_type(arrival_rate=2,show_summary=False,assigned_route=assigned_route,show_log=False)`

_Entity's Creation_

`Run_Sim(simulation_duration,3000,NumberofBatch,0.90)`

## Result

![image](https://github.com/Optikill/Final_Version/assets/124793811/55285329-6b81-4698-88b3-7c3095e68923)

`RES Q TIME` is the statistics of time entity spent in queue of the resource

`RES UTILIZATION` is the statistics of average utilization

![image](https://github.com/Optikill/Final_Version/assets/124793811/e947512d-5055-4a3a-8a36-a0734647596b)

`Q TIME` is the statistics of time entity spent in queue 

`TASK TIME` is the statistics of time entity spent in task
