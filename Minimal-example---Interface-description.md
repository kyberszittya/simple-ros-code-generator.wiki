# Preliminaries
We intended to create a code generator of ROS/ROS2 nodes to enable more rapid development by providing boilerplate middleware code. At the very least, this is inspired by a general publisher/subscriber definition. Furthermore, we intend to provide a state machine based synchronization method of incoming messages.

Also, our description will allow the integration of different behavior models, like fuzzy control system or hybrid dynamical system description. The description of such behaviors will not be discussed here.
# Getting started
In the following example, the description of an odometry node interface will be described. The interface at minimum has the following topics:
- __vehicle_status__: input, measured state of the vehicle's encoders.
- __vehicle/odom__: output, the calculated odometry since start.
- __vehicle/current_velocity__: output, the calculated current velocity in the frame of the vehicle.

The generated interface can be used to construct nodes through the extension of this interface.

# Complete interface description
The following description describes the odometry node:
```
network szenergy
{
	networktype ROS1
	topic_msgs
	{
		messagetype geometry_msgs/TwistStamped
		messagetype autoware_msgs/VehicleStatus
		messagetype nav_msgs/Odometry
	}
	topics
	{
		topic "vehicle/odom": Odometry;
		topic "vehicle_status": VehicleStatus;
		topic "vehicle/current_velocity": TwistStamped;
	}
	nodes
	{
		node KinematicVehicleModel in szenergy_kinematic_model namespace jkk
		{
			language Cpp
			parameters
			{
				parametergroup kinematicparameters generate true 
				{
					double wheelbase = 2.7 <1.2, 5.0> -> "kinematic_parameters.wheelbase"
					double track_width = 1.5 <0.7, 2.3> -> "kinematic_parameters.track_width"
				}
			}
			continuousstate
			{
				continuousstate kinematicstate;
			}
			inputs
			{
				inputport port_vehicle_status from vehicle_status estimated_freq 40 sample_tolerance 0.01
				{
					continuousstate kinematicstate
					updatefunction "updatevehiclestatus"
					syncstate kinematicstate
				}
			}
			outputs
			{
				outputport port_current_velocity to "vehicle/current_velocity" estimated_freq 40
				{
					
				}
				outputport port_update_odom to "vehicle/odom" estimated_freq 40
				{
					
				}
			}
		}
		
		
	}
}
```
First, we should name our network (collections of nodes) somehow.  We can then define in which middleware we want to generate the collection of nodes (in this example we generate in ROS1):
```
networktype ROS1
```
Currently we can define the messages of the topics as the following listing:
```
topic_msgs
{
	messagetype geometry_msgs/TwistStamped
	messagetype autoware_msgs/VehicleStatus
	messagetype nav_msgs/Odometry
}
```
We should next define the topics (with proper type defined) that the node is interfacing:
```
topics
{
	topic "vehicle/odom": Odometry;
	topic "vehicle_status": VehicleStatus;
	topic "vehicle/current_velocity": TwistStamped;
}
```
The node definition has numerous parameters of definition:
- The language of definition
- The input/output ports
- Parameters

A node can be defined as the following:

```
nodes
{
	node KinematicVehicleModel in szenergy_kinematic_model namespace jkk
	{
		language Cpp
		parameters
		{
			parametergroup kinematicparameters generate true 
			{
				double wheelbase = 2.7 <1.2, 5.0> -> "kinematic_parameters.wheelbase"
				double track_width = 1.5 <0.7, 2.3> -> "kinematic_parameters.track_width"
			}
		}
		continuousstate
		{
			continuousstate kinematicstate;
		}
		inputs
		{
			inputport port_vehicle_status from vehicle_status estimated_freq 40 sample_tolerance 0.01
			{
				continuousstate kinematicstate
				updatefunction "updatevehiclestatus"
				syncstate kinematicstate
			}
		}
		outputs
		{
			outputport port_current_velocity to "vehicle/current_velocity" estimated_freq 40
			{		
			}
			outputport port_update_odom to "vehicle/odom" estimated_freq 40
			{
			}
		}
	}	
}
```
The rule of defining a node is the following:
```
node <node_name> in <package_name>
{
parameters { [list of parameters] }
inputs { [list of input ports] }
outputs { [list of output ports] }
} 
```
The description of parameters is useful for different purposes. Parameter loading is often a tedious and repetitive task when developing ROS nodes. Also, it can allow the description of dynamic reconfiguration, which is also a systematic description.
It is usually useful to define parameters in a group. There are some libraries which has configuration structures, but it is possible to generate configuration structures for each parameter group and integrate them in the resulting node. For example, the following snippet indicates the generation of a structure with double parameter __wheelbase__ and __trackwidth__.
```
parametergroup kinematicparameters generate true 
{
	double wheelbase = 2.7 <1.2, 5.0> -> "kinematic_parameters.wheelbase"
	double track_width = 1.5 <0.7, 2.3> -> "kinematic_parameters.track_width"
}
```
In summary, the rule is the following:
```bnf
<double|bool|int|string> <parameter_name> = <default_value> < <min_value>, <max_value> > -> "<updating_attribute>"
```
Alongside this structure, a dynamic reconfiguration would be also generated with the following possible parameters:
- __wheelbase__: real value, can be set between 1.2 and 5.0, with a default value of 2.7, updating the class attribute "kinematic_parameters.wheelbase".
- __track_width__: real value, can be set between 0.7 and 2.3, with a default value of 1.5, updating the class attribute "kinematic_parameters.track_width".
# Generated abstract class
The generated abstract class has the following functionalities:
- Publisher/subscriber initialization
- Synchronizing state machine initialization
# Additional modifications to source
The code generator shall generate an abstract interface with the following abstract methods:
- __bool initPre()__: initialization sequence before middleware initialization.
- __bool initPost()__: initialization sequence after middleware initialization.
These methods must be overridden in the instantiated class.