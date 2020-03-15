## Special Return Types  

`never` - will never return, usually will throw an error or enter infinite loop  
`void` - appears as undefined, no return was implemented  
`any.class::definition` - usually refers to the constructor supername of the return type, can be null, same instance of this or new instance inheriting type  
`this` - return always same object, can be identified by constructor supername, use to chain subtypes  
`new` - return always new instance of the same object constructor, can be identified by constructor supername, use to chain subtypes  
`any` - in ProtoSS architecture is equal to Object type, can be null or undefined, and can create an error if set to a strict type  

## Special Property Values  

`any.class.definition` - usually refers to the constructor supername, can be null, same instance of this or new instance inheriting type, ProtoSS module constructor to create instances  
`this` - usually constructor sets circular reference to current object instance, use instance constructor supername to differ  
`new` - constructor creates new instance of the type as property  
`any` - in ProtoSS architecture is equal to Object type, can be null or undefined, and can create an error if set to a strict type, implementation comes from special setter method with interface type  
`now` - constructor sets current timestamp to property, can be Number or String  
`getter` - property type is defined as getter  
`setter` - property type is defined as setter  
`init` - property value is set once upon initialization of module or external method or wrapper function of the class  
`load` - value of property is loaded from require or another method, usually is unknown object, only identified by property type  
`module` - value is defined inside the module, set to the current module or comes from another module  
`const` - value is defined as constant to the same module or class and hard reference prepared for the property  
`supername` - value is string in format ProtoSS super qualified name  
`Any.other.text` - wild format is allowed and should be parsed, usually as cast constructor string, i.e. 1.Jan.2000 can be recognized as new Date('1 January 2000')  