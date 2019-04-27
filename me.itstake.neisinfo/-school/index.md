[neisinfo](../../index.md) / [me.itstake.neisinfo](../index.md) / [School](./index.md)

# School

`class School`

Basic object for get Information about Schools.

### Types

| Name | Summary |
|---|---|
| [SchoolRegion](-school-region/index.md) | `enum class SchoolRegion` |
| [SchoolType](-school-type/index.md) | `enum class SchoolType` |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `School(type: `[`School.SchoolType`](-school-type/index.md)`, region: `[`School.SchoolRegion`](-school-region/index.md)`, code: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`)`<br>Creates an school object within basic information. |

### Properties

| Name | Summary |
|---|---|
| [code](code.md) | `val code: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>School code of selected school. |
| [region](region.md) | `val region: `[`School.SchoolRegion`](-school-region/index.md)<br>School region of selected school. |
| [type](type.md) | `val type: `[`School.SchoolType`](-school-type/index.md)<br>School type of selected school. |

### Functions

| Name | Summary |
|---|---|
| [getMealMonthly](get-meal-monthly.md) | `fun getMealMonthly(year: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, month: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): JSONObject`<br>Get Meal data of Selected Month from NEIS Server. |
| [getSchedule](get-schedule.md) | `fun getSchedule(year: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, month: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, deep: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): JSONObject`<br>Get Schedule data of Selected Month from NEIS Server. |
| [getSchoolInfo](get-school-info.md) | `fun getSchoolInfo(): `[`SchoolInfo`](../-school-info/index.md)<br>Get basic school information from NEIS Server. |

### Companion Object Functions

| Name | Summary |
|---|---|
| [findSchool](find-school.md) | `fun findSchool(region: `[`School.SchoolRegion`](-school-region/index.md)`, name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): `[`ArrayList`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-array-list/index.html)`<`[`School`](./index.md)`>`<br>Use this function to lookup school by name and region. |
