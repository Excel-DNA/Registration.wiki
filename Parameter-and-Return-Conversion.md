Parameter conversions are applied independently for each parameter, as are the return conversions.
Each parameter and return conversion can apply a conversion function (which may or may not change the type) and may change the attributes associated with the parameter.

Parameter conversions may be associated with a particular type by adding a specific `Type` as the `TypeFilter`. If the `TypeFilter` is `null`, the conversion will run for all parameter types.

Suppose T1 is a type not supported by Excel-DNA, and we want to add a conversion so that parameters of type T1 will be accepted. For this we add a conversion `T2 -> T1`, which will take values of a supported type T2 and convert them to type T1. Then the parameter will be registered with type T2, the conversion will run and then the original function will receive a value of type T1.

In this case the LambdaExpression returned by the ParameterConversion will be an `Expression<Func<T2, T1>>` which takes a T2 and returns a T1. The ParameterConversion will be added to the ParameterConversionRegistration with a type of T1, indicating that it should be applied to parameters of type T1.

NOTE: 
```
The parameter conversion list is processed once per parameter.
Parameter conversions will apply from most inside, to most outside.
So to apply a conversion chain like
    string -> Type1 -> Type2
we need to register in the (reverse) order
    Type1 -> Type2
    string -> Type1

(If the registration were in the order
    string -> Type1
    Type1 -> Type2
the parameter (starting as Type2) would not match the first conversion,
then the second conversion (Type1 -> Type2) would be applied, and no more,
leaving the parameter having Type1 (and probably not eligible for Excel registration.)


Return conversions are also applied from most inside to most outside.
So to apply a return conversion chain like
    Type1 -> Type2 -> string
we need to register the ReturnConversions as
    Type1 -> Type2 
    Type2 -> string
```
