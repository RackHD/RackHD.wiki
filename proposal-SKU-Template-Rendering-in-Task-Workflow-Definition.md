(ORFS-172)

# Background

We have introduced SKU pack to wrap those SKU specified information, but now it is only limited for providing particular profile/template files, and its application area only covers for those that need profiles/templates, like OS bootstrap.

Meanwhile, we often need to define different tasks/workflows for different SKU, those tasks/workflows only differ in some SKU specified options, so if we extend the SKU pack data to task definition, we can simplify the design and use a uniform task to cover different SKUs.

For current task definition, the `options/context rendering` brings us flexibility. `SKU rendering` is analogue and then only difference is that rendering data is fetched from SKU pack.

# Example
## Example for Install OS
Below is an example about current [install-centos](https://github.com/RackHD/on-tasks/blob/master/lib/task-data/tasks/install-centos.js) task definition:
```javascript
{
    friendlyName: 'Install CentOS',
    injectableName: 'Task.Os.Install.CentOS',
    implementsTask: 'Task.Base.Os.Install',
    options: {
        version: null,
        repo: '{{api.server}}/centos/{{options.version}}/os/x86_64',
        profile: 'install-centos.ipxe',
        domain: 'rackhd'
    }
}
```

The `repo` options is defined as a template string (follows [mustache](https://mustache.github.io/) syntax), both `api.server` and `options.version` is a rendering item, `api.server` will be fetched from configuration file and default to *http://172.31.128.1:8080*, `options.version` is the `version` option field in the task itself.
Suppose user sets the `version` to *6.5*, then the `repo` will be dynamically rendered to *http://172.31.128.1:8080/centos/6.5/os/x86_64*.
(You can get some detail information about Task Templates/Rendering from this link: http://rackhd.readthedocs.org/en/latest/rackhd/tasks.html?highlight=task#task-templates)

In case that user wants to use his own `profile` and different `domain`, user either need to override the options every-time when triggers the workflow or have to define another workflow with those options are set to the preferred default values. Of course, if just for `profile`, we have implemented the profile overridden feature by SKU pack, but that force user must define its own profile with same name with RackHD's.

But by introducing the SKU, we can simplify the design to following:
```javascript
{
    friendlyName: 'Install CentOS',
    injectableName: 'Task.Os.Install.CentOS',
    implementsTask: 'Task.Base.Os.Install',
    options: {
        version: null,
        repo: '{{api.server}}/centos/{{options.version}}/os/x86_64',
        profile: '{{sku.installCentOSProfile}} || install-centos.ipxe',
        domain: '{{sku.vendorName}} || rackhd'
    }
}
```

The `sku.installCentOSProfile` and `sku.vendorName` will be fetched from SKU pack, if these fields are not found in SKU pack, they will default to the value after `||` operator.
The benefit we gain is user doesn't need to create multi tasks, the common task will cover all SKU cases and user is free to name his own profile file.

## Example for Set Max Cooling

Below is another example for fan controlling. Suppose we will define a workflow/task to drive the fan to maximum speed to gain max cooling. But IPMI doesn't have a standard command for fan controlling, vendors may define an OEM IPMI command for this feature, these OEM command differs across vendors and we are not able to predict all OEM commands.

Previously we need to define individual tasks for each vendor, but this becomes easy by leveraging SKU rendering:
```javascript
{
    friendlyName: 'Gain Maximum Cooling',
    injectableName: 'Task.Os.Set.Maximum.Cooling',
    implementsTask: 'Task.Base.Ipmi.Command',
    options: {
        command: '{{sku.setMaxCoolingCommand}}'
    }
}
```
The base task 'Task.Base.Ipmi.Command' points to job which will run a specified IPMI command in RackHD, just like the "Linux Command Job", but "Linux Command Job" runs command in Microkernel.
`sku.setMaxCoolingCommand` is the OEM command that will gain max cooling in target SKU platform, it is defined in SKU pack.

# Goals
 - Extend the SKU pack functionality to support configuration entries.
 - SKU configuration entries should support be organaized in hierachical structure, so SKU rendering can use path like `sku.bootstrap.centos.profile`, `sku.ipmi.maxCooling`.
 - Implement a function to do the template rendering using values from SKU configuration entries.
 - Inject the SKU template rendering to the [Task](https://github.com/RackHD/on-tasks/blob/master/lib/task.js) class.
 - SKU rendering happens when a Task instance is newly created (together with options rendering).
 - Task SKU template rendering should only use the SKU data that matches up with the target node's SKU.
 - Update SKU pack document to describe how to define configuration entries.
 - Update the [Workflow Tasks](https://github.com/RackHD/docs/blob/master/docs/rackhd/tasks.rst) document to describe the SKU rendering.

# Discussion
Give your further comment and suggestion into following Google Group thread: https://groups.google.com/forum/#!topic/rackhd/qUfiOuJbUus