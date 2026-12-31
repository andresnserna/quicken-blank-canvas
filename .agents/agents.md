# Development process: TDD (mandatory)
1. Before writing implementation code, write a failing test for the behavior.
2. Run it. Confirm it fails for the expected reason. Show me the output.
3. Write the minimum code to make it pass. No extra features.
4. Run the full test suite. All tests must pass.
5. Refactor only while tests are green.

## Rules:
- NEVER modify, skip, delete, or weaken an existing test to make it pass.
  If you think a test is wrong, stop and ask me.
- NEVER hard-code expected values to satisfy a test.

## Coding Practices:
- ALWAYS include a function doc for functions being written, if the specified behavior isn't clear, ask for clarification or make an empty function doc. classes have function docs, tests have function docs, classes have function docs, and files have a code comment at the top of then (so not really a function doc but still should be there) function docs should explain what goes into the function in regular terms, and what is expected to come out in regular terms
- testing: there should be a test for intended behavior, edge cases, corner cases and wild cases (wild meaning like, should never happen in normal use, but should be handled gracefully). edge cases are the limits of intended behavior, and might produce unintended results (like the largest datatype value put in somewhere, empty fields, null, etc) corner cases are a combination of edge cases at the same time
- make sure test names are short, specify the type of test (NORM, EDGE, CORNER, WILD) and explain in simple terms what is being tested in the function doc