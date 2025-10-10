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

2. **“I would change the following relationship types:
- Scooter <--> ParkingZone (bidirectional association, because parkingZone doesnt own the scooter, it just knows which scooters are parking there)
- ParkingZone --> Map (assoc from pzone to map, because map doesnt own the parkingzones, rather just knows where they are)
- Trip doesnt have any direct relationship with invoice. 
- PaymentTransaction does not have any direct relationship with the abstract User, but rather there should be an association from paymentTransaction to rider (riders are the ones who ride the scooters).
- Rider to KeyCard should be a composition (rider is the owner), because when rider is deleted, the keycard should also be deleted.
- PaymentTransaction --> Trip (payment knows about the trip, but the trip doesnt need to know about the payment)
- Invoice --> PaymentTransaction (because invoice needs to know about the payments, but payment doesnt need to know about the invoice)
- Rider --> trip (rider knows about the trips, but the trip doesnt need to know about the riders, because the PaymentTransaction knows about the trips and riders already)
- HumanResourceManager --> AdminResponsibility (because hr needs to know about their responisblities, but responisbility doesnt need to know about its hr managers)
- HRManager --> Employee (because hr manager needs to know their managed employees, but employee doesnt need to know their hr manager in our system)”**

3. **“Cost is derived variable from travelDistance + duration”**

4. **“Refer to the system description again, and for each relation: set a role and multiplicity on both end of the relation.”**

5. **“Also include qualifiers for the following relations (in () brackets):
parkingzone (scooterID) <--> Scooter (zoneID)
There are some more, but i think you can figure it out on your own now. Adjust the multiplicities accordignly as well.”**

6. **“You can see the errors your code produced from the pasted *(pasted a screenshot of the PlantUML web interface showing the error)* image. Fix them.”**

7. **“There are still errors, which you can see from the pasted *(pasted a screenshot of the PlantUML web interface showing the error)* image. Fix them.”**

### Assessment

The first three Copilot prompts delivered a solid PlantUML draft that already aligned better with my expectations than the Lucidchart output, and the assistant reacted quickly to structural tweaks like changing association directions. Problems appeared once I pushed for precise UML syntax in steps four through seven: adding qualifiers and end-specific multiplicities repeatedly broke the script, and the model could not recover even after I supplied screenshots of the errors. Despite those failures, Copilot still felt more flexible than Lucidchart because it engaged with the domain details and even suggested turning some associations into compositions, which helped me re-evaluate parts of the design.

#### Successes

- Made me think again in some cases, whether the relationship should be composition, aggregation or association. This actually helped to improve the existing model.

#### Shortcomings

- Could not implement qualifiers and per-end multiplicities without breaking PlantUML syntax, even after multiple prompts.
- Introduced errors when it attempted to create qualifiers. Failed to interpret the error screenshots, so each retry reintroduced different parsing issues.
- You can't interactively draw arrows and change the boxes in PlantUML UI. The only way to generate diagrams in PlantUML is through special code. In my opinion this introduces unnecessary complexity, becasue it is much easier for us to just draw arrows and boxes in UI (the main reason why we didn't use PlantUML). Not connected to AI capabilities, but just wanted to point it out.

#### Conclusion

Copilot Pro created a solid diagram from the very first prompt and repeatedly nudged me to reconsider the nature of several relationships, which strengthened the final design. I would recommend using it to initialize a model quickly and to challenge the existing diagram during later refinement rounds. Even when the assistant struggled with qualifiers, the back-and-forth forced me to reason about the constraints in a way that ultimately improved the manually maintained version.

---
---
---

## Overall Conclusion

Both experiments showed that AI can accelerate the early stages of UML modeling, but Copilot Pro delivered results that were closer to production-ready. A practical workflow emerges from the comparison: feed the system description to Copilot Pro, let it draft a PlantUML model, then recreate and refine that design in a free UI-editable and code-generating tool such as Modelio while continuing a back-and-forth with Copilot to sanity-check relationship choices. This hybrid approach blends the speed and idea-generation of Copilot with the precise visual control of traditional modeling software, producing a diagram that is both accurate and easy to maintain.
