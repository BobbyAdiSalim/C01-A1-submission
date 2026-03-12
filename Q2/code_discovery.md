### Question 2.1

- `StringOutputParser`

  found in line 22 of `libs\langchain-core\src\output_parsers\string.ts`. Knew the location from code navigation in Q1 since it is used in the example code.

- `BaseTransformOutputParser`

  found in line 20  of `libs\langchain-core\src\output_parsers\transform.ts`; found by navigating to the definition of the class using VSCode tools.

- `BaseOutputParser`

  found in line 105 of `libs\langchain-core\src\output_parsers\base.ts`; found by navigating to the definition of the class using VSCode tools.

- `BaseLLMOutputParser`

  found in line 19 of the same file: `libs\langchain-core\src\output_parsers\base.ts`; found by navigating to the definition of the class using VSCode tools.

- `Runnable`

  found in line 124 of `libs\langchain-core\src\runnables\base.ts`. Knew the location from code navigation in Q1 since it is crucial for understanding `pipe()`.

- `Serializable`

  found in line 98 of `libs\langchain-core\src\load\serializable.ts`; found by navigating to the definition of the class using VSCode tools.

---

### Question 2.2
- `libs\langchain-core\src\runnables\base.ts`
  Knew the location of this file from Q1. This file defines `Runnable` which is the parent class of `BaseLLMOutputParser`. This class allows the output parsers to be piped with the models and invoked using `pipe()` and `invoke()` respectively.

- `libs\langchain-core\src\output_parsers\base.ts`
  Found this file when navigating to the definition of `BaseOutputParser`. This file defines both `BaseOutputParser` and `BaseLLMOutputParser`. The `invoke()` implementation for all output parsers is defined in `BaseLLMOutputParser`, which calls the abstract method `parseResult()`. `BaseOutputParser` defines the implementation of `parseResult()`, which calls the key abstract method `parse()`. This method is implemented by all the concrete output parser classes, and it is crucial as it is the underlying function call for the `invoke()` implementation of the output parsers. 

- `libs\langchain-core\src\output_parsers\transform.ts`
  Found this file when navigating to the definition of `BaseTransformOutputParser`. This class defines the `transform()` wrapper and the underlying `_transform()` implementation. They allow the output parsers to take in an asynchronous stream of inputs (without this the output parsers can only be invoked when all of the input is ready). These two functions return a stream of output from the LLM. 
  
  In addition, this file also defines `BaseTransformOutputParser` which is the parent class of `JsonOutputParser` and `XMLOutputParser`. This class defines an abstract method `parsePartialResult()` which allows these output parser to cumulatively parse the output (as opposed to parsing chunk by chunk). This class also defines the boolean attribute `diff` and the method `_diff()`, which signals if the parsed result has changed and generates the diff respectively.
