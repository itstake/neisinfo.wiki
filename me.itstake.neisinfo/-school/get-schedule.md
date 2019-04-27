[neisinfo](../../index.md) / [me.itstake.neisinfo](../index.md) / [School](index.md) / [getSchedule](./get-schedule.md)

# getSchedule

`fun getSchedule(year: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, month: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, deep: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): JSONObject`

Get Schedule data of Selected Month from NEIS Server.

### Parameters

`year` -

`month` -

`deep` - Perform a deep find. this will make a lot of web requests, but you'll get details(which you can get with updateEventInfo() function in SchoolEvent object) for event.

**Return**
Schedule data based on JSON

