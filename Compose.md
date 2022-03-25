# Surface
* Surface ~= Cardview
* Makes code clearer and cleaner (can technically achieve through Modifier)

https://stackoverflow.com/questions/65918835/when-should-i-use-android-jetpack-compose-surface-composable

# Layout

Column/Row Scope

# Notes
* Composable functions can execute frequently and in any order
* Maintaining "State" to trigger recomposition
* Use `remember` to preserve state across recomposition i.e. not using it will re-initialize to default for each recomposition
* Calling the same composable in different parts of the app with contain its own internal state
* [State Hoisting] When you hoist the state, you can only modify the state at the hoisted level and not the lower level (function parameters are val by default)
* by delegate (saves having to type .value)
* In Compose you don't hide UI elements. Instead, you simply don't add them to the composition (not added to the generated UI tree)
* [Persisting State]
  - remember works as long as the composable is kept in the Composition (i.e. rotation kills it, configuration changes, process death)
  - use `rememberSaveable` in these cases
  - Light/Dark mode is a configuration change
* [Animation]
  - High/Low level APIs
  - `animateDpAsState`
* [State]
  - Stateless Composable
  - Stateful Composable
LazyColumn & LazyRow = RecyclerView
- Care importing `androidx.compose.foundation.lazy.items`

### CompositionLocal
