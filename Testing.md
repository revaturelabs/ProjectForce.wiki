### 9/24/19
Purpose: 
* Quality Assurance
* Methods actually work correctly
Tests covered are as followed:
* Methods: 
* testingMethod - Tests to see when a button is pressed in a lightning page, or when a record is updated or created in the database.

### 1/15/20

Overall notes:
* Coverage is currently 88% so the org is deploy-ready
* All Apex classes have some coverage, except ModalController
* Best practices (single, bulk, pos, neg, security) are followed except where noted

### Test classes and methods:

**ChartCalculationControllerTest**
* Covers 36 of 37 lines, 97%
* Built in Sprint 2 I think
* Has a custom TestSetup method that should likely get replaced by a DataFactory call
* 3 test methods, each testing a different method in ChartCalculationController
* Only tests the single/positive cases--needs work

**DataFactoryTest** 
* Covers 124 of 124 lines, 100%
* Has an empty TestSetup method with the code moved to the test method itself (could probably be moved back without harm) * Has 1 test method testing all DataFactory code
* Tests bulk, but no negative cases and no security coverage
* DataFactory gets called in all tests so coverage is high even without this dedicated test class
* You could feasibly turn DataFactory itself into a test class; currently we don't since we use it in anonymous windows to make dummy record info within the org

**TestGantController**
* Covers 32 of 34 lines, 94%
* No TestSetup, calls DataFactory in its one method
* Only tests positive case, and only with 20 records--needs work
* Should probably be renamed for consistency

**KanbanProjectTest**
* Covers 87 of 88 lines, 98%
* 9 methods, one for each KanbanProjectApexClass method
* Missing security testing in some methods

**ModalControllerTest**
* Empty test class, but you can go up the GitHub history to see outdated test methods from this Sprint and previous

**TableApexController**
* Covers 8 of 8 lines, 100%
* No TestSetup method, makes its own data
* 2 methods, one for each method in TableApex controller