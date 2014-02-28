### Project Objective
ValueBLBlock is an attempt to create a **simplest possible .NET AOP aspect injector** w/o imposing scary and esoteric nuances of AOP/IoC onto feature-function developers. The project is primarily focused on wrapping Data Access Layer (DAL), Business Logic Layer (BL), and Web Service Tier (WS) calls in a way that allows aspect classes to intercept and augment/expand/interrupt them.

The end result is expected to be a way of calling BL without having to explicitly maintain connections, explicitly handling exceptions, explicitly logging call outcomes, etc. All these auxiliary tasks, a.k.a. cross-cutting concerns, are left to the variable set of injectable aspect classes, which can be different from one caller tier, say, UI, to another, like Testing.

### A Little More Detail
AOP is great, but AOP frameworks tend to be complex, with steep learning curve. This project narrows the scope of AOP approach to mostly injecting aspects (logging, audit, performance monitoring, authorization, exception handling, etc.) into DAL/BL methods written in **.NET**, in a simplest way possible, w/o requiring feature-function developers to understand what AOP is. 

For example, how one may want to replace a frequently-used mediocre pattern of DAL/BL invocation.
Before:

    using(var dbConn = new SomeDbOrEntityConnection())
    {
        var resultSet = dbConn.DalOrBlMethodCall(parm1, parm2);
    }

After:

    public static Aspect[] Aspects
    {
        get
        {
            return new Aspect[]
            {
                new LoggerAspect(), 
                CacheFactory.GetRepository(), 
                new AuthorizationAspect(), 
                new SqlTraceAspect(),
                new MultiDbDtcTransactionAspect()
            };
        }
    }
    ...
    // BL call from UI, web service or test tier:
    var resultSet = AOP.GetProxy<SomeDbOrEntityConnection>(Aspects)
                        .Invoke(blContext => blContext.DalOrBlMethodCall(parm1, parm2));

### Design Tradeoffs

Design that makes using this framework easy, takes a little bit of a performance hit as our interception mechanism is slower than one found in complex IoC/AOP frameworks: our code weaving approach involves compiling expression trees, and compilation is where performance cost buried. Although "slower" is not prohibitive at all. Performance is in the range from thousands to tens of thousands calls per second, depending on types of method parameters and number of and speed of your CPU cores. 

To put this "slowness" in perspective, even a very fast **EF SQL database access** environment (local SQL DB, SSD drives, tables with only dozens of records, indexed queries) incurs, at worst, 15% of performance overhead due to our AOP, going from about 120 calls/second w/o AOP, to 105 cps with AOP. In real world scenarios our AOP overhead cost percentage is likely to be even smaller.

Assuming that main use case for adding aspects is to call DAL methods, which tend to be somewhat slow due to disk data I/O, our thousands TPS baseline throughput is a very good trade-off for the simplicity of augmenting your business logic with AOP.

For example, consider execution profile of the following code snippet, which calls our AdventureWorks 2008 Lite DAL method dbContext.QueryCustomerAddressesByCustomerID(customerIdWithManyAddresses) repeatedly during 2 second time period, and measures average call-per-second rate:

    [TestMethod]
    public void CallPerfDbContextAugmented()
    {
        long runsPerSec;

        using (var db = new AdventureWorksLT2008R2Entities())
        {
            runsPerSec = RunCounter.SpinPerSec(millisecToRun, () => 
                            db.GetProxy(doNothingAspects).List(inst => inst.QueryCustomerAddressesByCustomerID(customerIdWithManyAddresses))
                        );
        }
        this.TestContext.WriteLine("db.QueryCustomerAddressesByCustomerID(customerIdWithManyAddresses) augmented sequential base line test result: {0} calls/second.", runsPerSec);
    }

Expression.Compile(), the costliest part of our AOP code weaving implementation, takes only 12.85% of total execution time:
![Value.Framework AOP overhead cost when used with EF.](http://i.imgur.com/y4rcqqJ.png?1)
