# **Labels**

Labels are referenced by their type name and name

Example: Encryption.Encrypted (LabelTypeName.LabelValueName)

# **Pins**

Pins are referenced by the names of the incoming flows. 

Should there be multiple flows incoming into a single pin, then the names are seperated with a vertical bar **( | )** 

Example: data|request (flowName1|flowName2)

# **Lists of Pins and Labels**

Lists are represented through the elements separated by commas (whitespace optional).

Example:  Encryption.Encrypted, Location.EU

# Assignments
Assignments govern which labels are sent on the flows originating from the output pin. If there are multiple assignments in one output pin the assignments are executed from top to bottom, and the list of outgoing labels is only final once all assignments have been executed.


## **Types of Assignments**
### 1. Set Assignment
**set _ListOfLabels_** - Example: set Encryption.Encrypted, Location.EU

Adds the referenced labels to the outgoing labels.

### 2. Unset Assignment
**unset _ListOfLabels_** - Example: unset Location.EU

Removes the referenced labels from the outgoing labels.

### 3. Forwarding Assignment
**forward _ListOfPins_** - Example: forward data|request, other pin

Adds all labels incoming on the referenced pins to the outgoing labels.

### 4. Classic Assignment
**assign _ListOfLabels_ if _Term_ from _ListOfPins_** - Example: forward data|request, other pin

Evaluates the term, with the list of labels incoming on the referenced pins:

If the term is evaluated to true, the referenced labels are added to the outgoing labels.

If the term is evaluated to false, the referenced labels are removed from the outgoing labels.

# Terms

Terms are a combination of logical operators and label references.

### Types of Terms
1. Label Reference (e.g. Encryption.Encrypted): Evaluates to true if the referenced label arrived on one of the input pins referenced in the assignment. Otherwise evaluates to false.

2. !(Term) - Not-Operator (e.g. !Encryption.Encrypted): Inverts the value of the referenced term.

3. (Term) && (Term) - And-Operator (e.g. Location.NonEU && !Encryption.Encrypted): Logical And operation

4. (Term) || (Term) - Or-Operator (e.g. Location.EU || (Location.NonEU && !Encryption.Encrypted)): Logical Or operation

# Control Flows

It is possible to create classic assignments without any referenced labels (e.g. assign if true from data) to preserve control flows when working with our data flow analysis tool. (Even though the webeditor will flag that as an error, the converter is able to handle it)
