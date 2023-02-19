# Description
ConditionControlSystem is a plugin working in the background, which has one task, the management of ConditionEntry (condition entry). It means that external plugins register their condition via InterfaceHub and then all other plugins can query them to use them for specific purposes. Condition can be truth values (true/false), numeric values and text.<br>
But CCS has another background mechanic, the ConditionQueryParser function. The CQP has the task to convert various queries as a test into a boolean (true/false) value and then to perform an action if the boolean value is true. Thus in text form "If, else if" (if, else if, else) queries can be made. All this with variables. (Depending on which variables, a third plugin has to use them itself). Es gibt aber auch alle Standartvariabeln, welches CCS selbst einsetzt. This includes the own ConditionEntrys, which can also be linked with BMC Boni/Mali system, as well as various vanilla values and PlacerholderApi values.

# Features
- Manage all condition
- Handling queries as text