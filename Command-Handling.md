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

## Command gateways

A command gateway is a convenience wrapper of the ```Governor\Framework\CommandHandling\CommandBusInterface``` that wraps the Command payload in a  ```Governor\Framework\CommandHandling\GenericCommandMessage```. 

## Command bus

The command bus is responsible for the actual dispatch of the command to the correct handler as well as for the registration of the command handlers. The relation between commands and command handlers is 1..1, each command has exactly one handler registered. If multiple handlers would be provided for the same command the later will overwrite the subscription. 

The commands can be intercepted using the two built in mechanisms

1. Implementations of ```Governor\Framework\CommandHandling\CommandDispatchInterceptorInterface``` will be executed before a UnitOfWork has been started making it suitable for pre dispatch scenarios like validation and auditing.
2. Implementations of ```Governor\Framework\CommandHandling\CommandHandlerInterceptorInterface``` are executed after the UnitOfWork has been started and they are given a reference to it.

To subscribe/unsubscribe a command handler to a command bus the following methods are available

```php
interface CommandBusInterface
{
    public function subscribe($commandName, CommandHandlerInterface $handler);
   
    public function unsubscribe($commandName, CommandHandlerInterface $handler);
}
```

The methods expect the FQCN of the command and an instance of the ```CommandHandlerInterface``` that handles them.

## Command handler

Each command handler has to implement the  ```Governor\Framework\CommandHandling\CommandHandlerInterface``` interface which defines one method

```php
interface CommandHandlerInterface
{
    public function handle(CommandMessageInterface $commandMessage,
            UnitOfWorkInterface $unitOfWork);
}
```

A sample implementation of this interface could look like this

```php
class EmployeeHandler implements CommandHandlerInterface
{
    public function handle(CommandMessageInterface $commandMessage,
            UnitOfWorkInterface $unitOfWork)
    {
        if ($commandMessage->getPayload() === HireEmployeeCommand::class) {
            // hire an employee
        } else if ($commandMessage->getPayload() === FireEmployeeCommand::class) {
            // fire that sucker
        }
    }
}
```

The framework provides a more cleaner way using its annotated command handler implementations.

### Annotated command handler

You can turn any class into a command handler using the ```@Governor\Framework\Annotations\CommandHandler``` annotation. 