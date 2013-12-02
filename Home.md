### Project Objective
ValueBLBlock is an attempt to create a **simplest possible .NET AOP aspect injector** w/o imposing scary and esoteric nuances of AOP/IoC onto feature-function developers. The project is primarily focused on wrapping DAL/BL calls in a way that allows aspect classes to intercept and augment/expand/interrupt them.

The end result is expected to be a way of calling BL without having to explicitly maintain connections, explicitly handling exceptions, explicitly logging call outcomes, etc. All these auxiliary tasks, a.k.a. cross-cutting concerns, are left to the variable set of injectable aspect classes, which can be different from one caller tier, say, UI, to another, like Testing.

### A Little More Detail
IoCs are great, but when they are not well-understood, they are too often abused by carpet-bombing *every* dependency possible. This project narrows the scope of IoC pattern to only injecting aspects (logging, audit, performance monitoring, authorization, exception handling, etc.) into DAL/BL methods written in **.NET**, in a simplest way possible, w/o requiring feature-function developers to understand what IoC is.

I want to replace following, frequently-used mediocre pattern of DAL/BL invocation:

    using(var dbConn = new SomeDbOrEntityConnection())
    {
        var resultSet = dbConn.DalOrBlMethodCall(parm1, parm2);
    }

with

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

The design ensuring that using this framework is easy, takes a little bit of a performance hit as our interception mechanism is slower than in complex IoC/AOP frameworks due to expression tree compilation being used for code weaving. This "slower" is not prohibitive, though. It's from thousands to tens of thousands calls per second, depending on types of method parameters and number of and speed of your CPU cores. 

To put this "slowness" in perspective, even a very fast **EF SQL database access** environment (local DB, SSD drives, tables with only dozens of records, indexed queries) **incurs, at worst, 15% of performance overhead due to our AOP**, going from about 120 calls/second due to 105 cps. Slower setups will get smaller overhead percentage due to our AOP.

Given that main use case for adding aspects is to call DAL methods, which tend to be somewhat slow due to pulling data from disks, our thousands TPS baseline throughput is good bandwidth for your incredible simplicity of augmenting your business logic with AOP.

For example, consider execution profile of the following code snippet:

    [TestMethod]
    public void CallPerfDbContextAugmented()
    {
        long runsPerSec;

        using (var db = new AdventureWorksLT2008R2Entities())
        {
            runsPerSec = RunCounter.SpinPerSec(millisecToRun, () => 
                            db.GetProxy(doNothingAspects).Invoke(inst => inst.QueryCustomerAddressesByCustomerID(customerIdWithManyAddresses).ToList())
                        );
        }
        this.TestContext.WriteLine("db.QueryCustomerAddressesByCustomerID(customerIdWithManyAddresses) augmented sequential base line test result: {0} calls/second.", runsPerSec);
    }

Expression.Compile(), the costliest part of our AOP code weaving implementation, takes only 12.85% of total execution time:
![Value.Framework AOP overhead cost when used with EF.](http://i.imgur.com/y4rcqqJ.png?1)
