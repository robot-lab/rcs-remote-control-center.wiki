### Protocol:
**Message format** 

**Technical specifications**
* IP: 0.0.0.0
* port: 80
* HTTP-method: POST

**Message body of request to BL host**

    <root>
       <Scenario>
          <element>
             <command>special_command</command>
             <energy>energy_of_command</energy>
             <name>name_of_robot</name>
             <parallel>True or False</parallel>
             <time>time_of_command</time>
          </element>
          <element>
             <command>special_command</command>
             <energy>energy_of_command</energy>
             <name>name_of_robot</name>
             <parallel>True or False</parallel>
             <time>time_of_command</time>
          </element>
       </Scenario>
       <flag>e or 0 or 1</flag>
       <name>name of task</name>
    </root>

**The meaning of the fields**
* Scenario: set of commands, each command consists of the following fields
* command: name of the defined command
* energy: estimated energy expended
* name: a name predefined for each robot
* parallel: If true, then this and subsequent commands are executed in parallel
* time: estimated lead time
* name: name of scenario (unique)
* flag: e - output, 0 - control, 1 - monitoring
