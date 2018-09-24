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
       <flag>1</flag>
       <name>name of task</name>
    </root>

**Message body of response**

    <root>
       <id1>someData</id1>
       <id2>someData</id2>
    </root>