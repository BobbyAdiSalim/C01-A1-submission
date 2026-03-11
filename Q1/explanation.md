The following line of code:
```ts
const chain = prompt.pipe(model).pipe(outputParser);
```
constructs a `RunnableSequence` object which internally contains a list of runnables:
```ts
[prompt, model, outputParser]
```
. When `invoke()` is called, the `RunnableSequence` object calls `invoke()` on each `Runnable` object in the list; the output of one `Runnable` is passed as the input of the next via the argument to `invoke()`. The starting input is `{topic: "ice cream",}`, as provided by the user. Eventually, `chain.invoke()` will return the output of `outputParser`.

`prompt` is a `ChatPromptTemplate` object, which takes the topic input and the prompt from the constructor call:
```ts
[["human", "Tell me a short joke about {topic}"],]
```
. It inserts the specified topic into `{topic}` and creates an object that represents the prompt (input for `model`).

The `model` takes in the preprocessed prompt and generates a response as an `AIMessage` object. This response is then passed into the `outputParser`, which converts the `model`'s response to a plain string for the user.