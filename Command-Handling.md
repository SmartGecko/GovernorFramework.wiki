# Command Handling

State changes in the domain are started by commands. Commands are objects that represent the intent and provide all the required data in order to successfully execute them.

## Commands
Commands in Governor are simple POPOs and by nature should be immutable. The intent of the command should be clear by reading the command name. 

In PHP to achieve immutability declare all members private, initialize them in the constructor and provide getters only.

```php
class HireEmployeeCommand 
{
    private $employeeIdentifier;
    private $ssn;
    // .....

    public function __construct($employeeIdentifier, $ssn)
    {
        $this->employeeIdentifier = $employeeIdentifier;
        $this->ssn = $ssn;
    }
    
    public function getEmployeeIdentifier()
    {
        return $this->employeeIdentifier;
    }

    public function getSsn()
    {
        return $this->ssn;
    }
}
```

