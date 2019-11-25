# Welcome to the Testing wiki

This page contains a list of all of the components for which we would need to create or update tests.
<p>Dear Product Owners, please add corresponding issues/items for writing tests in the current sprint where components are being developed (or for already developed components that need test coverage).</p>

## [Content](#content)
- [Testing checklist](#test-details)
- [Best practices](#best-practices)
- [Useful resources for various testing aspects](#useful-resources)
- [Components per team](#components-per-team)
- [Important notes](#important-notes)

## Testing checklist

We would need to take care to cover the following checklist in our component (unit) testing:

* TBD

You can check some Agular-recipes [here](https://github.com/juristr/angular-testing-recipes)

Back to [Content](#content)

## Best practices when writing tests
* Use beforeEach() to set up the context for your tests.
* Make sure the string descriptions you put in describe() and it() make sense as output.
* Use after() and afterEach() to cleanup your tests if there is any state that may bleed over.
* If any one test is over 10 lines of code, you may need to refactor the test.
* If you find yourself repeating the same code for many tests, refactor the common code into a helper function.

Back to [Content](#content)

## Useful resources for various testing aspects
Please note that the resources below may contain specifics regarding Angular tests with Karma. However, general concepts are explained in there and can be used for testing with Jest.

* [Angular Testing Guide](https://angular.io/guide/testing)
  * [Service testing](https://angular.io/guide/testing#service-tests)
  * [Component basic testing](https://angular.io/guide/testing#component-test-basics)
  * [Component test scenarios](https://angular.io/guide/testing#component-test-scenarios)

* [Angular Unit Testing Quick Start](http://angulartestingquickstart.com/)

Back to [Content](#content)

## Components per team
|Branch|Latest check| 
|---|---|
|develop|November 21st, 2019|

### General (all teams use it):
* [ ] store service
  * Please write tests in .spec.ts for the store service component when you make a change there (add method, observable, etc).

### Team LSD:
* [ ] create-new-task
* [ ] project-page
* [ ] project-teaser
* [ ] task
* [ ] task-list
* [ ] task-list-item-team
* [ ] team-card
* [ ] team-member

### Team SHA:
* [ ] home
* [ ] project-action
* [ ] project-card
* [ ] toolbar
* [ ] user action
* [ ] projects service

### Team Wingardium Codiosaaa
* [ ] register-card
* [ ] signup-form
* [ ] auth service

Back to [Content](#content)

## Important notes
* The component is the template (.html) and the class (.ts) working together. So in our component .spec.ts file we can write tests that check the DOM part of the component and tests that check the component class with all its methods and properties.
* If the component has dependencies (example: some service being used by the component), we might want to consider using the TestBed to both create the component and its dependencies (as Mocks - mock the service it uses).
**Example:**
TBD

Back to [Content](#content)
