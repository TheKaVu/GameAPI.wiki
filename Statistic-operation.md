# Statistic interface
## Info
Statistic interface is the root for all the statistics. It is a generic interface of `<T extends Number>` which simply means the `T` can only be a number. Statistic are counted automaticly and manually during the game. The user can define how and when they are counted.

## Usage
### Declaration
The `.statistic` package contains a subpackage `.common` which contains six predefined statistic interfaces of all six primitive numeric types. Those are ment to be implemented to create a statistic as the concept is to make one class per one. There is also an abstract class `LockableStatistic` that adds an ability to lock whole statistic, thus making it irresponsive for any value change operation.

Statistic declaration using `IntStatistic` interface: 
```java
import dev.kavu.gameapi.statistic.common.IntStatistic;

import java.util.HashSet;
import java.util.Set;

public class MyStatistic implements IntStatistic {
    
    @Override
    public Integer getDefault() {
        return 0;
    }

    @Override
    public Set<Trigger<?>> getTriggers() {
        return new HashSet<>(); // No triggers
    }
}
```

Statistic declaration using `IntStatistic` interface: 
```java
import dev.kavu.gameapi.statistic.LockableStatistic

import java.util.HashSet;
import java.util.Set;

public final class MyLockableStatistic extends LockableStatistic<Integer> {

    @Override
    public Integer getDefault() {
        return 0;
    }

    @Override
    public Set<Trigger<?>> getTriggers() {
        return new HashSet<>();
    }
}
```

### Triggers
Statistic are automaticly counted using Trigger objects. Triggers are triggered when the particular event is called.