# Code Reading Log

_Unless specified otherwise, I navigated through class and method definitions using the navigation tools built into VSCode._

- Started at `libs\langchain-core\src\output_parsers\string.ts` to inspect the `StringOutputParser` class since that is used in Q1 and I already know where the class definition is (line 22 of this file).
- Inspected the definition of `StringOutputParser`'s parent class, which is `BaseTransformOutputParser`; found in `libs\langchain-core\src\output_parsers\transform.ts` (line 20)
- Inspected the definition of `BaseTransformOutputParser`'s parent class, which is `BaseOutputParser`; found in `libs\langchain-core\src\output_parsers\base.ts` (line 105)
- Inspected the definition of `BaseOutputParser`'s parent class, which is `BaseLLMOutputParser`; found in the same file on line 19.
- Noticed that `BaseOutputParser` inherits from `Runnable`, which I know from question 1 is in `libs\langchain-core\src\runnables\base.ts` on line 124
- Inspected the parent class of `Runnable`, which is `Serializable`; found in `libs\langchain-core\src\load\serializable.ts` on line 98.
- Noticed that `Serializable` does not have a parent class; thus stopped going up the inheritance chain.
- Observed the required classes for the diagram in the handout. Noticed that the ones whose name seems like concrete implementation classes are `StringOutputParser`, `JsonOutputParser`, and `XMLOutputParser`. Will look for the inheritance hierarchy of the other two classes.
- Searched for the term `"class JsonOutputParser"` in the whole repository to find the class definition; found it in line 10 of `libs\langchain-core\src\output_parsers\json.ts`.
- Noticed that `JsonOutputParser` inherits from `BaseCumulativeTransformOutputParser`. Navigated to its definition in line 69 of `libs\langchain-core\src\output_parsers\transform.ts`.
- Noticed that `BaseCumulativeTransformOutputParser` inherits from `BaseTransformOutputParser`, a class that we visited previously. 
- Searched for the term `"class XMLOutputParser"` in the whole repository to find the class definition; found it in line 39 of `libs\langchain-core\src\output_parsers\xml.ts`.
- Noticed that it inherits from `BaseCumulativeTransformOutputParser`, which is the same parent class as `JsonOutputParser`.
