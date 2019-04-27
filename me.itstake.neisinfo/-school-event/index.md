[neisinfo](../../index.md) / [me.itstake.neisinfo](../index.md) / [SchoolEvent](./index.md)

# SchoolEvent

`class SchoolEvent : JSONObject`

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `SchoolEvent(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, code: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, date: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, info: JSONObject)`<br>`SchoolEvent(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, code: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, date: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [code](code.md) | `val code: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [date](date.md) | `val date: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [name](name.md) | `val name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Functions

| Name | Summary |
|---|---|
| [updateEventInfo](update-event-info.md) | `fun updateEventInfo(school: `[`School`](../-school/index.md)`): JSONObject`<br>This will update event's info with details about it. But It needs request to web. |
