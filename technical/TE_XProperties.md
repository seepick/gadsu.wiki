
The xproperties system is a custom, generic key-value datastore implementation for TCM fields.
Its integrated in the view with all its features (modification check, loading/reading client),
the service and persistence layer. The definition of an xproperty was designed to be as easy as possible,
whereas the counterpart, the UI, should be as simple as possible as well.

Each field has a type, right now only (multi) enum type is available. Future versions might support as well: single enum, string, boolean, integer, percentage, ...

Each field has three different representation:

1. The original **XProp** representation as it is defined in the registry.
1. The **CProp** view representation which holds the current client's entered value.
1. The **SProp** database representation, which holds only the stringified version of key and value (each type has to define how it can be de/serialized as a string).

## Sample XProps definition

The aim is to make the definition is simple/short as possible (minimal characters needed to type to increase entropy),
whereas there are some technical restrictions.
On the one hand the access of xprops must be supported by auto-completion, on the other hand they need to be
programmatically accessable (list of, find by key). 

This is a sample of how the implementation works right, it could be improved a bit though.

```Kotlin
object XProps : XPropsFinder by XPropsFactory {

    private val eager_sleep = SleepOpts.TiredInEvening
    enum class SleepOpts(val opt: XPropEnumOpt) {
        TiredInMorning     (opt("Sleep_TiredInMorning")),
        TiredInEvening     (opt("Sleep_TiredInEvening")),
        ProblemsWakeUp     (opt("Sleep_ProblemsWakeUp")),
        ProblemsFallAsleep (opt("Sleep_ProblemsFallAsleep"))
    }
    val Sleep = enum("Sleep")

}
```

## Sample View Access


A custom renderer

```Kotlin
class SampleView(modificationChecker: ModificationChecker, bus: EventBus) : MyView {

    private val fields = Fields<Client>(modificationChecker)
    private val renderer = CPropsRenderer(fields, bus)

    init {
        val form1 = FormPanel()
        renderer.addXProp(XProps.Sleep, form1)
        
        add(form1)
    }
    
    override fun isModified(client: Client): Boolean {
        return fields.isAnyModified(client)
    }

    override fun updateFields(client: Client) {
        renderer.updateFields(client)
    }

    fun readProps(): CProps {
        return renderer.readCProps()
    }
}
```

## Diagram

The following diagram shows a conceptual design of the XProperties implementation.
The actual implementation differs a bit and is still under ongoing development -always change a running system! ;)

![XProperties_Diagram.png](https://github.com/christophpickl/gadsu/wiki/XProperties_Diagram.png "XProperties Diagram")
