# Code Discovery

1. `libs\langchain-core\src\runnables\base.ts`
    
    Found by going to the definition of `pipe()` via VSCode navigation tools from the example code found in `examples\src\langchain-classic\guides\expression_language\get_started\basic.ts`.

    #### Key Methods / Classes:
    - `Runnable`
    - `RunnableSequence`
    - `pipe()`

    This file tells us that `pipe()` returns a new `RunnableSequence` object (which itself is a `Runnable`). 

    In the example code given to us, `prompt` is the result of a chain of `pipe()` calls, which creates a nested `RunnableSequence` (acts similar to a linked list of `Runnables`).

2. `libs\langchain-core\src\prompts\chat.ts`
    
    I wanted to find out what the inheritance hierarchy for `ChatPromptTemplate` looks like and how it calls `pipe()`. Again, I started at the `basic.ts` example file, and went to the definition of `ChatPromptTemplate`, which is in this `chat.ts` file.

    #### Key Methods / Classes:
    - `ChatPromptTemplate`
    - `BaseChatPromptTemplate`
  
3. `libs\langchain-core\src\prompts\base.ts`

    I started going down the inheritance chain, which is as follows:
    `ChatPromptTemplate` -> `BaseChatPromptTemplate` -> `BasePromptTemplate` -> `Runnable`, which I found in this `prompts\base.ts` file.

    #### Key Methods / Classes:
    - `BasePromptTemplate`
