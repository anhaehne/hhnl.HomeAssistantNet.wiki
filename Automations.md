# Automations

Automations are written in code and allow you to interact with Home Assistant. 
This automations are just code, you can of cause do whatever is possible in .net.

Automations are all methods that:
- Are decorated with the `AutomationAttribute`
- Are `public` and non `static`
- Are declared in `class` that is not static
- Return either `Task` or `void`

