Parameter conversions are applied independently for each parameter, as are the return conversions.
Each parameter and return conversion can apply a conversion function (which may or may not change the type) and may change the attributes associated with the parameter.

Parameter conversions are either 'Global' or are associated with a particular type. Global conversions are processes for all parameters.

A parameter conversion is registered (perhaps indirectly) as a delegate with signature `delegate LambdaExpression ParameterConversion(Type parameterType, ExcelParameterRegistration parameterRegistration);`. 

Suppose T1 is a type not supported by Excel-DNA, and we want to add a conversion so that parameters of type T1 will be accepted. For this we add a conversion `T2 -> T1`, which will take values of a supported type T2 and convert them to type T1. Then the parameter will be registered with type T2, the conversion will run and then the original function will receive a value of type T1.

In this case the LambdaExpression returned by the ParameterConversion will be an `Expression<Func<T2, T1>>` which takes a T2 and returns a T1. The ParameterConversion will be added to the ParameterConversionRegistration with a type of T1, indicating that it should be applied to parameters of type T1.


