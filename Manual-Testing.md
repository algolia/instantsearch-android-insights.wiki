Use "Algolia" filter in Logcat
Clear app data before each test


#### Test 1 - Sending conversion event

- Open the demo app with wifi
- Click on the buy button of any product
- Verify a conversion event is send using Logcat

#### Test 2 - Sending click event

- Open the demo app with wifi
- Click on any product
- Verify a click event is send using Logcat

#### Test 3 - Single Periodic Job

- Open the demo app with wifi
- Send a couple of events
- Close the app
- Open the app again
- Open Stetho, check there is only one job in the database. Job Id should be 1.

#### Test 4 - Events sent immediately

- Open the demo app with wifi
- Send a couple of events
- Verify events are sent immediately using Logcat

#### Test 5 - Testing retention of events

- Open the demo app with wifi
- Turn airplane mode ON
- Send 10 events
- Turn airplane mode OFF
- Kill the app
- Verify 10 events are sent after 15 minutes using Logcat

#### Test 6 - Test flushing of event

- Open the demo app with wifi
- Turn airplane mode ON
- Send 10 events
- Turn airplane mode OFF
- Send one more event
- Verify 11 events are sent immediately using Logcat

#### Test 7 - Stress test

- Open the demo app with wifi
- Turn airplane mode ON
- Click any products a hundred time
- Turn airplane mode OFF
- Kill the app
- Verify a bunch of events are sent after 15 minutes using Logcat


