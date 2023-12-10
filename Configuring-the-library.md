# Configuration module / provider

The library is shipped with configuration providers that you can customize to your liking.  
By default, you can find them in `<root>/theming/nuidity.config.module.ts`.  
The file contains both the module & standalone versions, and they should already be imported as needed.

The `providers` array lists all of the possible configurations you can use, and they're all optional.  
Each feature has a unique configuration, but they follow the same principle : 

- Default configuration, internal to the library
- User-made configuration, created in the configuration module
- Call-specific configuration, injected when the feature is used

Each configuration is optional (you can provide all, some or none), and they all get merged at runtime.  
The priority is `call-spec > user-made > default`.  
*(i.e. default configuration gets overwritten by user-made, which is overwritten by call-spec)*

Each configuration is `Partial`, which means you do not need to provide all options for it to work.