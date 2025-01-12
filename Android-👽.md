## Configurations

### Kotlin version
Refers to the Kotlin programming language, including the compiler and defaults libraries. When you include this dependency in your project, you are incorporating these libraries to write Kotlin code.

### Plugin Kotlin version
It is the set of tools that integrates the Kotlin compiler into the Gradle build system. This integration enables Gradle to understand and compile Kotlin code, in addition to proviting tasks for compilation, testing, and other operations.

## Basic concepts

### App Components
App components are the essential building blocks of an Android app. Each component is an entry point through which the system or a user can enter your app. Some components depend on others.
There are four types of app components:
- Activities
- Services
- Broadcast receivers
- Content providers
Each type serves a distinct purpose and has a distinct lifecycle that defines how a component is created and destroyed. The following sections describe the four types of app components.

#### Activity
It is a class within the Android framework that serves as the entry point for the app's graphical interface. Every app with a visual interface must have at least one to make interaction with users possible.

Purpose of an Activity:
- Manage the User Interface (UI): Connect the app's code to a visual layout (XML or Composable).
- Entry point for user interactions: It's where the user performs actions like clicking, typing, swiping, etc.
- Control navigation: Android allows you to navigate between different Activities to display new screens, like moving from a login screen to a home screen.
- Manage lifecycle events: The Activity handles what happens to the screen during events like screen rotation, multitasking, or interruptions (e.g., incoming phone calls).

An Activity has a lifecycle who defines how it is created, started, resumed, paused, stopped, and destroyed.
  |    Method    |     Description     |  Next method  | Previous method |
  |--------------|---------------------|:-------------:|:---------------:|
  | onCreate()   | Called when the Activity is first created. Sets up the main elements of the user interface (like create views, bind data to lists, linking the layout). | onStart() | - |
  | onRestart()  | Called after your activity has been stopped, prior to it being started again.| onStart() | onStop() |
  | onStart()    | Called when the activity is becoming visible to the user. | onResume() or onStop() | onCreate() or onRestart() |
  | onResume()   | The Activity is now visible and in the foreground, on the top of activity stack. The user can interact with it. | onPause() | onStart() or onPause() |
  | onPause()    | Called when another Activity or event interrupts the current Activity, losing the foreground state (e.g., receiving a notification). Implementations of this method must be very quick because the next activity will not be resumed until this method returns. | onResume() or onStop() | onResume() |
  | onStop()     | Called when the Activity is no longer visible. This is typically used to stop animations and refreshing the UI, etc. | onRestart() or onDestroy() | onPause() |
  | onDestroy()  | The Activity is being destroyed and its resources are released. This can happen either because the activity is finishing (someone called Activity.finish on it), or because the system is temporarily destroying this instance of the activity to save space. You can distinguish between these two scenarios with the isFinishing() method. | - | onStop() |

#### Services
It is the component used to keep an app running in the background to perform long-running operations or to perform work for remote processes, e.g. play music while the user is on different app. A Service does not provide a user interface (UI) and another component, such as an activity, can start the service and let it run or bind to it to interact whit it.
There are two types of service that tell the system how to manage an app:
1 - Started services:
Tell the system to keep them running until their work is completed, e.g. sync some data in the background or play music even after the user leaves the app.
- Music playback is something the user is directly aware of, and the app communicates this to the system by indicating that it wants to be in the foreground, with a notification to tell the user that it is running. In this case, the system prioritizes keeping that service's process running, because the user has a bad experience if it goes away.
- A regular background service is not something the user is directly aware of, so the system has more freedom in managing its process. It might let it be killed, restarting the service sometime later, if it needs RAM for things that are of more immediate concern to the user.

2 - Bound services:
Run because some other app (or the system) has said that it wants to make use of the service. A bound service provides an API to another process, and the system knows that ir needs to keep process B and its services running for A. Further, if process A is something the user cares about, then it knows to treat process B as something the user also cares about.
Because of their flexibility, services are useful building blocks for all kinds of higher-level system concepts. Live wallpapers, notification listeners, screen savers, input methods, accessibility services, and many other core system features are all built as services that applications implement and the system binds to when they run.

#### Broadcast receivers
A broadcast receivers is a component that lets the system deliver events to the app outside a regular user flow so the app can respond to system-wide broadcast announcements. Because broadcast receivers are another wel-defined entry into the app, the system can deliver broadcasts even to apps that aren´t currently running.
So, for example, an app can schedule an alarm to post a notification to tell the user about an upcoming event. Because the alarm is delivered to a BroadcastReceiver in the app, there is no need for the app to remain running until the alarm goes off.
Many broadcasts originate from the system, like a broadcast announcing that the screen is turned off, the battery is low, or a picture is captured. Apps can also initiate broadcasts, such as to let other apps know that some data is downloaded to the device and is available for them to use.
Although broadcast receivers don't display a user interface, they can create a status bar notification to alert the user when a broadcast event occurs. More commonly, though, a broadcast receiver is just a gateway to other components and is intended to do a very minimal amount of work.
For instance, a broadcast receiver might schedule a JobService to perform some work based on an event using JobScheduler. Broadcast receivers often involve apps interacting with each other, so it's important to be aware of the security implications when setting them up.

#### Content providers
A content provider manages a shared set of app data that you can store in the file system, in a SQLite database, on the web, or on any other persistent storage location that your app can access. Through the content provider, other apps can query or modify the data, if the content provider permits it.
For example, the Android system provides a content provider that manages the user's contact information. Any app with the proper permissions can query the content provider, such as using ContactsContract.Data, to read and write information about a particular person.
It is tempting to think of a content provider as an abstraction on a database, because there is a lot of API and support built in to them for that common case. However, they have a different core purpose from a system-design perspective.
To the system, a content provider is an entry point into an app for publishing named data items, identified by a URI scheme. Thus, an app can decide how it wants to map the data it contains to a URI namespace, handing out those URIs to other entities which can in turn use them to access the data. There are a few particular things this lets the system do in managing an app:
- Assigning a URI doesn't require that the app remain running, so URIs can persist after their owning apps exit. The system only needs to make sure that an owning app is still running when it retrieves the app's data from the corresponding URI.
- These URIs also provide an important fine-grained security model. For example, an app can place the URI for an image it has on the clipboard, but leave its content provider locked up so that other apps cannot freely access it. When a second app attempts to access that URI on the clipboard, the system can let that app access the data using a temporary URI permission grant so that it accesses the data only behind that URI, and nothing else in the second app.

### Intent
Intent is an object who binds components (Activities, Services, Broadcasts) to each other at runtime. It is messengers that request an action from other components, whether the component belongs to your app or another.
An intent is created with an Intent object, which defines a message to activate either a specific component (an explicit intent) or a specific type of component (an implicit intent).
For example, an intent might convey a request for an activity to show an image or to open a web page. In some cases, you can start an activity to receive a result, in which case the activity also returns the result in an Intent. You can also issue an intent to let the user pick a personal contact and have it returned to you. The return intent includes a URI pointing to the chosen contact.
For broadcast receivers, the intent defines the broadcast announcement. For example, a broadcast to indicate that the device battery is low includes only a known action string that indicates battery is low.

### ContentResolver
Unlike activities, services, and broadcast receivers, content providers are activated when targeted by a request from a ContentResolver. The content resolver handles all direct transactions with the content provider, and the component performing transactions with the provider calls methods on the ContentResolver object. This leaves a layer of abstraction for security reasons between the content provider and the component requesting information.

### Manifest fie
Before the Android system can start an app component, the system must know that the component exists by reading the app's manifest file, AndroidManifest.xml. Your app declares all its components in this file, which is at the root of the app project directory.

The manifest does a number of things in addition to declaring the app's components, such as the following:
- Identifies any user permissions the app requires, such as internet access or read-access to the user's contacts.
- Declares the minimum API level required by the app, based on which APIs the app uses.
- Declares hardware and software features used or required by the app, such as a camera, Bluetooth services, or a multitouch screen.
- Declares API libraries the app needs to be linked against (other than the Android framework APIs), such as the Google Maps library.

## Test
In Android, automation tests could be split in two types basically: Unit tests and Instrumentation tests

### Unit Tests
This kind of test run in local JVM and normally has focus on independent components from Android framework. Normally these test are safe in app/src/test/kotlin.

#### Unit Tests with JUnit

### Instrumentation Tests
Hava a rude dependency of Android components and they need to run on real device or emulator. This tests are save in app/src/androidTest/kotlin




Notes:
- Dependencias que serão utilizadas apenas pelo framework de teste são declaradas com testImplementation
- MockWebServer: biblioteca que permite simular requisições e respostas de chamadas HTTP (simula API)
- AssertJ: Permite efetuar asserções de forma simpes e clara
- Mockito: Cria mocks de interfaces e configurar comportamento
- Android Architecture Components Core Testing: para acessar a classe InstantExecutorTaskRule que troca a thread de background utilizada pelo Architecture Componentes para executar de forma sincrona. 