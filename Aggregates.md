# Aggregates

An aggregate represents the basic building block - it is an entity that guarantees consistency within its boundaries. Each aggregate is uniquely identified by its identifier - Governor currently limits the identifier to strings and encourages users to use UUIDs as identifiers.

Governor provides the following abstractions in order to implement an aggregate

## Basic aggregates

Each aggregate has to implement the ```Governor\Framework\Domain\AggregateRootInterface```.

The framework provides ```Governor\Framework\Domain\AbstractAggregateRoot``` which is a basic implementation that provides a ```registerEvent(Governor\Framework\Domain\DomainEventInterface)``` method that you can call in your business logic method to have an event added to the list of uncommitted events. The implementation will keep track of all uncommitted registered events and make sure they are forwarded to the event bus when the aggregate is saved to a repository.

## Event sourced aggregates

In order to use the event sourcing capabilities the aggregates must implement either the ```Governor\Framework\EventSourcing\EventSourcedAggregateRootInterface``` or its abstract implementation ```Governor\Framework\EventSourcing\AbstractEventSourcedAggregateRoot ```. 

It defines an additional method ```initializeState(Governor\Framework\Domain\DomainEventStreamInterface $domainEventStream)``` on top of the basic ```AggregateRootInterface``` which is used to rebuild the aggregate state from the event stream.

## Annotation support

As a convenience feature governor provides the ```Governor\Framework\EventSourcing\Annotation\AbstractAnnotatedAggregateRoot``` that uses annotations to specify event handlers and aggregate identifiers leading to a less verbose code opposed to the ```AbstractEventSourcedAggregateRoot ```. 

These examples demonstrate the obvious differences

```php
class Employee extends AbstractEventSourcedAggregateRoot 
{
    private $identifier;

    public function __construct($identifier, $ssn)
    {
        $this->apply(new EmployeeHiredEvent($identifier, $ssn));
    }

    public function fire() 
    {
        $this->apply(new EmployeeFiredEvent($this->identifier, $this->ssn));
    }

    public function getIdentifier()
    {
        return $this->identifier;
    }

     protected function handle(DomainEventMessageInterface $event)
     {
         switch ($event->getPayloadType()) {
             case 'EmployeeHiredEvent':
                 $this->identifier = $event->getEmployeeIdentifier();
                 $this->ssn = $event->getSsn();
                 break;
             case 'EmployeeFiredEvent':
                 //
                 $this->markDeleted();
                 break;
         }
     }
    
}
```

```php
class Employee extends AbstractAnnotatedAggregateRoot
{
    /**
     * @AggregateIdentifier
     */
    private $identifier;

    public function __construct($identifier, $ssn)
    {
        $this->apply(new EmployeeHiredEvent($identifier, $ssn));
    }

    public function fire() 
    {
        $this->apply(new EmployeeFiredEvent($this->identifier, $this->ssn));
    }

    /**
     * @EventHandler
     */
    protected function onEmployeeHired(EmployeeHiredEvent $event)
    {
        $this->identifier = $identifier;
        $this->ssn = $ssn;
    }

    /**
     * @EventHandler
     */
    protected function onEmployeeFired(EmployeeFiredEvent $event)
    {
        $this->markDeleted();
    }
}
```