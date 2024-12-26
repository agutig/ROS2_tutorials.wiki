# ROS2 Tutorial: Custom Interfaces (msgs) [ENGLISH / INGLES]

* Author: Agutig (Álvaro "Guti" Gutiérrez García)
* Last revision: May 2024
* ROS 2 Version: Humble
* OS: Linux Ubuntu

## Summary

Interfaces in ROS 2 represent the messages that facilitate communication. There are three types of interfaces: `.msg`, `.srv`, and `.action`. However, this tutorial will only cover `.msg`.

Although these interfaces can be designed specifically for a given package, it is recommended to create them in a separate and independent package. This is because, conceptually, other nodes could receive and understand custom messages (interfaces) even if the publisher/subscriber node packages were designed to work exclusively in pairs.

## Tutorial

### 1. Create the package independently. It doesn’t matter if you generate it using the C++ or Python instruction.


```Terminal
    c++:               ros2 pkg create --build-type ament_cmake <package_name>
```

```Terminal
    python:          ros2 pkg create --build-type ament_python <package_name>
```


### 2. Delete everything in the package except the `CMakeLists.txt` and `package.xml` files.

<img src="https://github.com/agutig/media_repository/blob/main/ros2_custom_interfaces_tutorial/empty_package_0.png" width="275" height="150">

### 3. Create a folder named `msg` where the `.msg` structures will be stored. The structure should look like this:

<img src="https://github.com/agutig/media_repository/blob/main/ros2_custom_interfaces_tutorial/empty_package_1.png" width="275" height="160">

### 4. In the `msg` folder, create your first `.msg` file that will define the structure of the messages. 

**NOTE**: The first letter of the file name must be uppercase.

<img src="https://github.com/agutig/media_repository/blob/main/ros2_custom_interfaces_tutorial/empty_package_2.png" width="275" height="180">

### 5. Inside this file, we will add the elements needed for our interfaces. The structure we should follow is:

```
type variable_name
```

Example for an image-type `.msg`

```
# Custom.msg

uint16 original_width
uint16 original_height

uint8[] vector_r #R matrix flattened into a vector
uint8[] vector_g #G matrix flattened into a vector
uint8[] vector_b #B matrix flattened into a vector
```

The built-in types that can be used are described in more detail in the official documentation, available at the following [link [1]](https://docs.ros.org/en/foxy/Concepts/About-ROS-Interfaces.html). From this link, the following tables detailing these basic types and their arrays can be retrieved.

#### Basic Types
| Type name | C++             | Python          | DDS type          |
|-----------|-----------------|-----------------|-------------------|
| bool      | bool            | builtins.bool   | boolean           |
| byte      | uint8_t         | builtins.bytes* | octet             |
| char      | char            | builtins.str*   | char              |
| float32   | float           | builtins.float* | float             |
| float64   | double          | builtins.float* | double            |
| int8      | int8_t          | builtins.int*   | octet             |
| uint8     | uint8_t         | builtins.int*   | octet             |
| int16     | int16_t         | builtins.int*   | short             |
| uint16    | uint16_t        | builtins.int*   | unsigned short    |
| int32     | int32_t         | builtins.int*   | long              |
| uint32    | uint32_t        | builtins.int*   | unsigned long     |
| int64     | int64_t         | builtins.int*   | long long         |
| uint64    | uint64_t        | builtins.int*   | unsigned long long|
| string    | std::string     | builtins.str    | string            |
| wstring   | std::u16string  | builtins.str    | wstring           |

#### Arrays
| Type name                  | C++                  | Python          | DDS type         |
|----------------------------|----------------------|-----------------|------------------|
| static array              | std::array<T, N>     | builtins.list*  | T[N]             |
| unbounded dynamic array   | std::vector          | builtins.list   | sequence         |
| bounded dynamic array     | custom_class<T, N>   | builtins.list*  | sequence<T, N>   |
| bounded string            | std::string          | builtins.str*   | string           |

Additionally, the official documentation [[1]](https://docs.ros.org/en/foxy/Concepts/About-ROS-Interfaces.html) covers interesting points (and examples) to consider when handling potential issues with types, memory, or simply optimizing information encoding to compress it as much as possible. Here's a brief summary:

* Limitations on array and string sizes.

```
int32[] unbounded array (of integers)  
int32[5] array limited to 5 positions (of integers)  
int32[<=5] array with up to 5 positions (of integers)  

string string of unlimited size  
string=10 String of exactly 10 characters  
string<=10 String of up to 10 characters  
```


* Assign default values in the interfaces.

```
type name default_value
```

* Assign constant values to the interfaces so that they are fixed.

```
type NAME = fixed_value
```
_Remember to use **UPPERCASE** for constant names._

### 6. Configure the `CMakeLists.txt`. The following lines must be added:

```txt
find_package(rosidl_default_generators REQUIRED)  # Needed to add to use interfaces
find_package(builtin_interfaces REQUIRED)         # Needed to add to use interfaces

# Add this lines too
rosidl_generate_interfaces(${PROJECT_NAME}
 "msg/Nombre_interfaz.msg"                                  # Adding the created interfaces
 DEPENDENCIES builtin_interfaces
)

ament_export_dependencies(rosidl_default_runtime)  # This line is also necesary
```

### 7. Configure the `package.xml`. Simply add the following lines:

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>  <!-- Add this-->
<exec_depend>rosidl_default_runtime</exec_depend>               <!-- Add this-->
<member_of_group>rosidl_interface_packages</member_of_group>    <!-- Add this-->
```

### 8. Finally, all that remains is to use the interface in other projects.

#### 8.1. C++
To add them:

```cpp
#include "package_name_interface/msg/interface_name.hpp"  #WATCH OUT: use lowercase
```

_Note: It is put as an .hpp file even if you have not defined any .hpp file as such to declare an msg object._

```cpp
package_name_interface::msg::InterfaceName msg;  #WATCH OUT: use UPPERCASE
```

And finally, we can fill its attributes as follows:


```cpp
msg.width = 1920;   
msg.height = 1080;   
```


#### 8.2. Python
To use your custom interfaces in a Python project:

Import the interface from your package:

```python
from package_name_interface.msg import InterfaceName
```
and to declare a msg object

```python
msg = InterfaceName()
```

And finally we can fill in its attributes as:

```python
msg.width = 1920
msg.height = 1080
```
----------------------------------------------------------------
## Referencias
[1] ROS 2 Documentation, "About ROS Interfaces," ROS 2 Foxy Documentation, 2024. [Online]. Available: https://docs.ros.org/en/foxy/Concepts/About-ROS-Interfaces.html. [Accessed: 26-Dec-2024].

