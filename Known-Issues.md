### When using `FluentTest`, and `[Example]`, NUnit tests run as "inconclusive".

This is as a result of http://resharper-support.jetbrains.com/requests/9159

#### Workaround
In the class that has `[Example]`, add:
```c#
        // This is a workaround for http://resharper-support.jetbrains.com/requests/9159
        [Then]
        public override void RunScenario()
        {
            base.RunScenario();
        }
```