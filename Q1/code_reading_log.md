# Code Reading Log

_Unless specified otherwise, I navigated through class and method definitions using the navigation tools built into VSCode._

- First I set up VSCode navigation tools to help me find definitions and implementations of functions.
- Started by checking if the provided example code in the handout is from the repository by searching for lines of code from the example in the repository; found the exact file at `examples\src\langchain-classic\guides\expression_language\get_started\basic.ts`
- Went into the definition of `pipe()` as the handout suggested; found it in `libs\langchain-core\src\runnables\base.ts` as a method in the `Runnable` class. (line 615)
- Noticed that `pipe()` returns a `RunnableSequence`, then inspected the `RunnableSequence` class.
- Confused whether the chained `pipe()` calls create a nesting `RunnableSequence` object.
- Noticed that `RunnableSequence` overrides the `pipe()` method (line 2105) and that it creates a list of `Runnable` objects in a single `RunnableSequence` instead of nesting.
- Checked the definition of `invoke()` from the example code; found it as an abstract method in `Runnable`.
- Found the `invoke()` implementation in`RunnableSequence`, which calls `invoke()` of all the `Runnable` components of the object.
- Confused on how the `ChatPromptTemplate` and the other classes can call `invoke()`.
- Inspected the inheritance of `ChatPromptTemplate`; found an inheritance chain that extends to `Runnable`, and that `invoke()` is implemented by `BasePromptTemplate` in `libs\langchain-core\src\prompts\base.ts`.
- Similarly, found the implementations of `invoke()` that are used by the `model` and `outputParser`.
- Confused about how the `AIMessage` object is built (because it is a requirement for the diagram).
- Inspected the definition of `generatePrompt()`, which seems to be the main function call in the `invoke()` implementation in `BaseChatModel` (definition on line 846 of `libs\langchain-core\src\language_models\chat_models.ts`)
- Found the underlying function call underneath a lot of wrapper functions, which is the abstract `_generate()` method (line 857)
- Found implementation of the abstract method in `ChatOpenAI` (libs\providers\langchain-openai\src\chat_models\index.ts: line 655)
- Checked the `responses._generate()` call, but cannot find the `AIMessage` object being built here. Hence, decided to stop looking down this path.
- Found that the `completions._generate()` call creates an object with an `AIMessage` object as one of the members. Concluded that the object returned by `_generate()` contains the `AIMessage` object.
- After re-reading the implementation of `BaseChatModel`, realized that `OutputMessageType`, which is the return type of the `invoke()` implementation in `BaseChatModel`, defaults to `AIMessageChunk`, which implements `AIMessage`. 
- Re-examined the inheritance hierarchy of `ChatOpenAi`.
- `ChatOpenAI` is a subclass of `BaseChatModel<CallOptions, AIMessageChunk>`: the `OutputMessageType` is confirmed to be an implementation of `AIMessage`.