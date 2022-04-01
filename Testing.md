## Mobile UI Testing
- Jose Alcerreca
- Testing against different screen sizes/resolutions
- Instrumented tests called that because they use a class in the framework called instrumentation - bridge between your test and your app
however, you can use roboelectric to run UI tests locally and those are not instrumented tests?
screenshot tests referred separately as screenshot tests
- UI Tests - Espresso or Compose Tests - Can communicate with the app and the test - read the state and inject events ex: clicks and verify the state that you are asserting against is what you expect

Unit Tests

Test Strategy Considerations
- Type of app
- Experience of team and how willing they are to write tests
- CI System
  - pre-commit hooks
  - pre-submit hooks

Testing Pyramid
1. E2E
2. Integration
  - View Model Tests - TDD
3. Unit Tests
  - Good candidates
    - Isolated from Android framework
    - Mathematical functions
    - Edge cases
    - Should be super fast ~1ms - Gradle permitting
  - Flows - tricky and can uncover a lot of bugs!
    - Observability
    - Multiple values

- Fakes in your test folder
- Create interfaces for classes when you know you have to test and will create a fake or know you will need to replace it later
- No need to mock when writing tests
- Don't need to add open everywhere
- Typically put in separate files
  - Interface with private implementation next to it and the factory function
  - Private class and public/internal function that creates an instance of that in the same file

Interfaces primarily in domain module, impl in another module

Object vs class 32:52
Do you want your fakes to have state or have steps to be programmed with specific return value
- mocks vs subs
- fakes for everything or doubles
- mock: used when you want to verify that something was called, more sophisticated stub because it records the calls that you've made
- using mockito to program a double to return something specific and don't verify that any methods were called, then that is called a stub, can't create a stub in mockito without creating a mock
- Very specific naming for fakes - distinguish with something you may use later on that's programmable? i.e. if it's static, be specific 

37:39

- Injecting dispatchers
  - ui tests usually in app module, need to build whole app for it or module has to depend on app module
- Use fakes now instead of mocks
- Regression tests
- smoke tests - monkey wrenching, injects random stuff - random clicks
- unit UI tests
- implementation vs debugimplementation imports test, androidtests
- test runner
- Compose preview + tests
- generic tests, can be run on any platform any device any language

---

## [TDD on Android - 2019](https://www.youtube.com/watch?v=WW5TL7070xU)

### Quotes
- "Code without tests is bad code, any code without test is a legacy code"
- "How do you know something works when you don't have a test for it?" - Uncle Bob
- "Refactoring without good test coverage is changing shit" - Martin Fowler

### History
- Test first from XP in 1999 - Kent Beck
- TDD in 2003 - Kent Beck 

### 3 Rules of TDD
1. Write failing test before production code
2. Don't write more than is sufficient to fail or fail to compile
3. Must not write more production code than sufficient to make failing test pass

### Red Green Refactor
1. Create a unit test that fails (make it fail)
2. Write enough production code to make test pass (make it pass)
3. Clean up mess (make it right)

### Other Tips/Observations
- Write it down, don't get distracted!!!
- Write the tests that force you to write the code you want to write
- Microsteps
- Development Speed? 
- Less stress
- Don't need to be in the flow, due to micro additions
- __Redux in Android__
- Integration test
- Mock dependencies only

### Resources
- [TDD for those who don't need it - Presentation](https://www.youtube.com/watch?v=a6oP24CSdUg)
- [Expert Excuses for Not Writing Unit Tests](https://leanpub.com/expertexcusesfornotwritingunittests)

---
