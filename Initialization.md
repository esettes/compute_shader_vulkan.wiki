## 1. Create an instance

The very first thing needed is to create an instance, which is the connection between the application and the Vulkan library. Some details about the application it's specifies to the driver here.

````c
VkInstance  g_instance;

void	create_instance(void)
{
     VkInstanceCreateInfo   instance_info;

     instance_info.sType = VK_STRUCTURE_TYPE_INSTANCE_CREATE_INFO;
     vkCreateInstance(&instance_info, NULL, &g_instance);
}
```` 

Validation layers are defined here.

## 2. Physical device

Enumerate all physical devices from the instance and set with which GPU will the aplication work. `vkGetPhysicalDeviceProperties` used with a `VkPhysicalDeviceProperties` structure allows to see significant information about each device. This info can be seen using any debugger.

```c
VkPhysicalDevice    g_physical_device;

void	get_physical_device()
{
	VkPhysicalDevice    devices[100];
	uint32_t            count = 100;

	vkEnumeratePhysicalDevices(g_instance, &count, devices);
	g_physical_device = devices[0];
}
```

Contains two important aspects:
- Memory: When we want to allocate memory to the resources, it must be handled through the physical device. 
- Queues: Process commands submitted to the GPU in FIFO order.

## 3. Queues

A __queue__ is the way that an application and the device communicate. When we submit a command, we'll have to submit it to a queue.

A physical device may support different types of queues that originate from different queue families and each family of queues allows only a subset of commands, in another words, each family queues have many queues. 

> Example family queues:
> - Graphics: Family that process graphic commands.
> - Compute: Famlily for processing compute shaders(generic commands).
> - Transfer: Family for processing data transfer operations.

Family queues can be and often are combinations of these.

Enumerate the supported family queues for the device and then obtain the index for the queue (or queues) needed for the application.

```c
uint32_t    g_compute_queue_index;

void	create_device_and_compute_queue(void)
{
	VkQueueFamilyProperties families[20];
	uint32_t                count = 20;

	vkGetPhysicalDeviceQueueFamilyProperties(g_physical_device, &count, families);
	g_compute_queue_index = 0;
	while ((g_compute_queue_index < count) && ((families[g_compute_queue_index].queueFlags
		& VK_QUEUE_COMPUTE_BIT) == 0))
	{
		g_compute_queue_index++;
	}
```

## 4. Logical Device

To interact with the Physical device, a __Logical device__ must be configurated and created, because we can't interact directly with it. It acts as an interface to the physical device. 

Most Vulkan objects are created on the device, and we use the reference to the Logical device to state which device to create those objects on.

This is where the family queues are specified, the needed extensions and where device features are enabled(e.g. Geometry Shader, anisotropy, wide lines, etc). 

In Vulkan 1.1 Validation Layers are defined here(depracated).

If more than one different configuration is needed, several logical devices can be created for the same physical device.


<br>

## Work in progress ..

<br>

## 4. Command pool - command buffer
.

## 5. Shader module

Shader bindings

Pipeline layout and descriptor set 

## 6. Pipeline
.

## 7. Submit info
.

## 8. Synchronization

Fences are objects used to synchronize the CPU and GPU.




