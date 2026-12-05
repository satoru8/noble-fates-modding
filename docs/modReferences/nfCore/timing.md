# Timing

## IntervalTimer

```csharp
private readonly NFCore.IntervalTimer cleanupTimer = new NFCore.IntervalTimer(5f);

public override void Tick(float dt)
{
    if (cleanupTimer.Check((float)TimeManager.Instance.seconds))
        DoCleanup();
}
```

## Debouncer

Coalesce bursts of change events into one delayed action:

```csharp
private NFCore.Debouncer updateDebouncer = new NFCore.Debouncer(0.2f, UpdateGenerators);

public void OnSomethingChanged()
{
    updateDebouncer.Mark((float)TimeManager.Instance.seconds); // resets the delay window
}

public override void Tick(float dt)
{
    updateDebouncer.Process((float)TimeManager.Instance.seconds); // fires when due
}
```

## API Reference

### NFCore.IntervalTimer
| Method | Description |
|--------|-------------|
| `Check(now)` | True once per `interval` seconds |
| `Reset(now)` | Restart the interval |

### NFCore.Debouncer
| Method | Description |
|--------|-------------|
| `Mark(now)` | Register a change event |
| `Process(now)` | Fire the action when the delay elapses |
| `Reset()` | Clear pending state |
