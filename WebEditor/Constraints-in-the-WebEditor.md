This chapter explains the neverFlow semantics used for specifying constraints in the WebEditor. The DSL is based on [this publication](https://ieeexplore.ieee.org/abstract/document/9425847) by Hahner et al.

# General Syntax:

`[DataSourceSelector] [VertexSourceSelector] neverFlows [VertexDestinationSelector] [ConditionalSelector]`

The constraint DSl allows for specifying where data with specific properties (source, characteristics) is not allowed to flow.

Either DataSourceSelector or VertexSourceSelector or both need to be set.

The ConditionalSelector is optional.

All Selectors marked as invertible can be inverted with the "!" Character.

## DataSourceSelector:

The Data Source Selector allows for the specification of properties from which the data to be constrained is selected. 

Options:
1. Single Data Characteristic (invertible) - `data Type.Value` - E.g. `data Encryption.Encrypted`
2. List of Data Characteristics (invertible) - `data Type1.Value1, Type2.Value2` - E.g. `data Encryption.Encrypted, Location.NonEU`
3. Variable Name - `data named Type` - E.g. `data named Encryption`

## VertexSourceSelector/VertexDestinationSelector:

The Vertex Selectors allow for specifying where data is not allowed to come from or flow to.

Options:
1. Vertex Characteristic (invertible) - `vertex Type` - E.g. `vertex Location.NonEU`
2. Vertex Type - `vertex type VertexType` - E.g. `vertex type STORE`
> 2.1 Types:
> > 2.1.1 DFD: STORE, PROCESS, EXTERNAL

> > 2.1.2 PCM: USER, SEFF, CALLING, RETURNING

## ConditionalSelector

The Conditional Selector is optional and allows for a more precise specification of the properties of the Destination Vertex.

Options:
1. VariableConditionalSelector (invertible) - `where present Variable` - E.g. `where present $Location`
> 1.1 Variable Name: $Location

> 1.2 List of Values: NonEU, Encrypted

2. EmptySetOperationConditionalSelector - `where empty intersection(Variable1, Variable2)` - E.g. `where empty intersection($Location, (NonEu, Encrypted))`

