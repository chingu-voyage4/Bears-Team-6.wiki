## What to cover (React): 

* component snapshots (conditional rendering situations also),
* component event handlers (props to have been called, or actions to be dispatched),
* component lifecycle methods,
* utilities: validators, formatters, other pure functions,
* reducers (with action creators, maybe also transformations, composed in pipes),
* sagas, 
* anything responsible of behaviour.

## Impure / network-related behaviour:

* modules should be mocked. No real net / FS interaction should be left in unit tests.

## What is good test coverage:

* measured for statements and functions,
* but not for branches and lines.
* coverage should be between *50%* and *90%*.

## Health

* tests should never fail, 
* should never be commented out,
* but can be left "skipped" for some time.
* if test can not be fixed, it should be removed,
* tests should assert behaviour, not implementation (otherwise anyone should feel free to remove it),
* it's ok to write tests after the code,
* one should never refactor not-covered code (in bad case we should write tests and only then change implementation),
* it's ok to write test (or fix test) **of ANYONE'S CODE**, **in ANY branch**, **for ANY task**.

## Definite reasons to decline pull-request:

* tests are failing,
* not-tested code was refactored,
* coverage dropped below 50% _(except cases when there were no 50% coverage yet)_.

_(all other mistakes should be fixed continiously during work)_