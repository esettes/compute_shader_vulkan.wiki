## Initialization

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

Vulkan's goal is to achieve the best possible performance, so it doesn't handle any kind of exception. If the app crashes, you don't know why. To enable exception or malpractice handling, Vulkan has some type of layers that enable different types of debugging and exception handling. This layers must be declared in the instance. Besides, you also need to create exception handlers throughout the program.

You can check the avaible layers with `vkEnumerateInstanceLayerProperties`.


