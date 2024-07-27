## Configurations

### Kotlin version
Refers to the Kotlin programming language, including the compiler and defautls libraries. When you include this dependency in your project, you are incorporating these libraries to write Kotlin code.

### Plugin Kotlin version
It is the set of tools that integrates the Kotlin compiler into the Gradle build system. This integration enables Gradle to understand and compile Kotlin code, in addition to proviting tasks for compilation, testing, and other operations.

## Test

In Android, automatization tests culd be split in two types basicly: Unit tests and Instrumentations tests

### Unit Tests
This kind of test run in local JVM and normaly has focus on independent components from Android framework.Normaly these test are save in app/src/test/kotlin.

#### Unit Tests with JUnit

### Instrumentation Tests
Hava a rude dependency of Android components and they need to run on real device or emulator. This tests are save in app/src/androidTest/kotlin




Notes:
- Dependencias que serão utilizadas apenas pelo framework de teste são declaradas com testImplementation
- MockWebServer: biblioteca que permite simular requisições e respostas de chamadas HTTP (simula API)
- AssertJ: Permite efetuar asserções de forma simpes e clara
- Mockito: Cria mocks de interfaces e configurar comportamento
- Android Architecture Components Core Testing: para acessar a classe InstantExecutorTaskRule que troca a thread de background utilizada pelo Architecture Componentes para executar de forma sincrona. 