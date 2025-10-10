## First Approach: Lucidchart AI

I first decided to experiment with Lucidchart AI. I chose it because it offers a free, browser-based environment for automatically generating UML class diagrams from natural-language descriptions of a system. I wanted to explore how a visual-first, user-friendly platform interprets system specifications and transforms them into structured models without requiring manual coding. Lucidchart AI also provides interactive editing and layout capabilities, making it convenient to refine the generated diagrams and observe how the tool organizes relationships between classes in a more visual and intuitive way.

### Prompts Used

#### Initial Prompt
1. **“You have to make a UML class diagram for an imaginary scooter sharing system based on the following description:**

   *[pasted GitHub repo wiki system description here]*.”

#### Follow-Up Prompts
2. **“The boxes are too thin, make them wider so they are more readable.”**

3. **“The boxes are still too thin, make them wider so they are more readable. Also make them wider next time you need to make any changes to the diagram.”**

4. **“Provide roles and numbers for the associations as was given in the description.”**

5. **“There must be association numbers and roles on each side of the association arrow. Bidirectional associations should be shown as a single line with arrowheads on each end, or just a single line between classes with no arrowheads.”**

6. **“There are still no association numbers and roles on each side of the association arrow. You also didn’t change the style of bidirectional arrows as I asked you. Make these changes now.”**

7. **“What are these `<>` symbols on User and StatusType? If you meant it as an enumeration, then you got it wrong for the User. User is not an enumeration, but rather an abstract class.”**

8. **“You didn’t make the User italic and remove the `<>` symbols. Try again.”**

### Assessment

Lucidchart AI managed to correctly identify the main classes, attributes, and associations, and it generated a clear layout with appropriate generalization and association arrows. However, it failed to implement most of my detailed follow-up instructions.

#### Successes
- The tool correctly captured class names and attributes from the description and produced a usable first draft of the model faster than creating one from scratch.

#### Shortcomings
- Out of all the prompts, only the first (initial generation) and the fourth (adding association roles and numbers) were executed mostly as I had hoped.
- The subsequent refinements, such as adjusting arrow styles, ensuring bidirectional associations were properly displayed, and applying correct multiplicities, were largely ignored or incorrectly applied.
- The lack of precision and flexibility in handling complex UML formatting (e.g., bidirectional associations, role names, qualifiers, or italics for abstract classes) significantly reduced its usefulness for detailed modeling work.
- Lucidchart cannot generate code from the diagrams (at least not the free version). Not connected to the AI capabilities, but still wanted to point this out.

#### Conclusion

While the AI-generated model provided a decent structural overview, it did not fully match the quality and completeness of the manually designed diagram from Task #2. The AI approach could have saved some initial setup time, but it still would have required extensive manual corrections to ensure accuracy and compliance with UML conventions. I would not recommend using this approach not only because it doesn't provide useful enough output, but also because LucidChart does not provide a way to generate code from the diagrams.

## Second Approach: GitHub Copilot Pro

As a second approach, I used GitHub Copilot Pro (GPT-5 Codex model) in VSCode in agent mode to generate PlantUML code for the same system description. I selected this option because Github Copilot Pro is free of charge for university students and represents a coding-oriented generative AI specialized in understanding structured languages and software design patterns. I wanted to compare how a code-centric LLM interprets the same requirements compared to a diagram-centric tool, and to see whether it can produce a more detailed or syntactically precise UML model. This dual-tool approach allowed me to explore the strengths and limitations of both visual and code-based AI-assisted modeling workflows.

### Prompts Used

#### Initial Prompt

1. **“Create me a UML Class Diagram in PlantUML. For that, create me a plantuml code file in the current folder.
The UML Class Diagram has to be generated based on the following imaginary system's description:**

   *[pasted GitHub repo wiki system description here]*.”

#### Follow-Up Prompts

TODO

### Assessment

TODO

#### Successes

TODO

#### Shortcomings

TODO

#### Conclusion

TODO
TODO: As a sidenote, we didnt use plantUML because there was no way to edit the produced diagrams by hand on UI (drawing arrows by hand, moving the boxes, etc). Would have introduced substantial ovrehead, because we would have essentially had to learn a new language (imo much slower than just drawing boxes on the UI like with Modelio).

---
---
---

## Overall Conclusion

TODO
