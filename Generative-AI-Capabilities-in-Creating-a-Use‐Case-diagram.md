## Eraser

I first tried to create a use-case model with the AI used in the previous homework, but after experimenting I understood, that Lucidchart doesn't support creation of use-case diagrams currently. I therefore searched online and found the most popular tool for creating a use-case diagram: Eraser. Eraser is easy to use - it is browser-based and supports creation of models using natural language. Since it's also the first result that appears in Google when you search "use-case diagram ai generator", I believe it's also widely used. Therefore I decided to try it.

### Prompts Used

1. **Generate a use-case model for the following system. Make sure that the model has at least 10 use-cases, 4 actors, four association types, including generalization of use-cases and generalization of actors, “extend”, “include” relationships and any other elements principal for use-case modelling.**
***[pasted GitHub repo wiki system description here]*.”**

Erased AI then asked me some clarifying questions:
1. What is the priority or main goal for this use-case model? For example, should it emphasize user interactions, system processes, or administrative workflows? 

Answer: The model should emphasize user interactions with the system. It should also include administrative workflows.

2. Which additional actors or external systems should be explicitly included besides Rider, Technician, HumanResourceManager, and Payment Service if any?

Answer: Scooter

3. How should the generalization of actors be represented in terms of abstraction levels? Should the model focus on abstract classes like User and Employee, or emphasize concrete roles like Rider and Technician?

Answer: The model should focus on concrete roles, but should still include at least 1 generalization for actors. The generalization doesn't have to be explicitly linked with a use-case, but can be.

4. Are there any complex conditions or exceptions within the main flows (e.g., unlocking, parking validation, payment) that should be explicitly modeled as included or extended use cases?

Answer: If the user ends a scooter ride and the scooter is parked outside the permitted ParkingZone, then a violation fee will be added.

2. **The diagram doesn't include a generalization association between use-cases, include that as well.**

3. **The association connectors overlap with each other too much, make them not overlap.**

4. **The extend association should also include the "condition" and "extension point", so it is more clear how it applies to the use-cases.**

### Assessment

Eraser added the correct amount of use-cases (>10), and actors (>4), and it managed to include most associations as well in the model, that I explicitly stated were required. However, it lacked the capability to "clear up" the diagram after it was generated, meaning that the connectors overlapped with each other. Also, the AI didn't include the generalization association between use-cases, so it didn't follow my instructions completely.

#### Successes
- The tool generated a good first draft of the would-be use-case diagram. It included the correct amount of actors and user-cases in the diagram and had most of the associations included as well.
- Possibility to further edit the model.

#### Shortcomings
- Even though the AI asked me clarifying questions, I feel like it didn't quite understand my responses or took them into account when generating the model. E.g. the violation fee condition was not added to the model.
- The tool is useful for creating an initial draft of a model, but finalizing the model requires human input to the model as well. AI itself couldn't do the job 100%.
- The AI didn't make a "clean" diagram, as the connectors were overlapping, which meant that the diagram was hard to read.

#### Conclusion

Eraser proved to be a good tool for generating an initial draft of the would-be use-case diagram. The end result did not quite match the quality and precision I had hoped for however, as there were many aspects of the generated model that were lacking. I liked the approach where it asked me clarifying questions for generating the model (like a human would), but in the end I feel like it didn't change much.

## ChatGPT 

The second model I decided to try out was ChatGPT. CHatGPT includes a plugin called Diagrams: Flowcharts & Mindmaps, which is specifically made to generate diagrams from natural language input. However, this version is not free-of-charge, and requires a subscription to OpenAI ChatGPT to use. The plugin uses the application blocksandarrows to generate the diagrams.

### Prompts Used

1. **Generate a use-case model for the following system. Make sure that the model has at least 10 use-cases, 4 actors, four association types, including generalization of use-cases and generalization of actors, “extend”, “include” relationships and any other elements principal for use-case modelling.**
***[pasted GitHub repo wiki system description here]*.”**

2. **this is not a use-case diagram. the actors are not differentiated with other parts of the diagram for example**

3. **explain who the actors are here, and list the use-cases**

4. **can you reformat the diagram? keep the logic you have in it exactly the same, but place the actors on the left and right side of the system boundary, which itself should be placed in the middle.**

5. **Also add to this diagram use-case generalization**

### Assessment

Although the model first misunderstood me and generated a graph-style visualization, not a proper UML use-case diagram, it fixed its answer on the following answers. It generated the correct amount of use-cases and actors for the model, and included all the associations that I explicitly wanted. The model itself has been formatted quite clearly, with different colors used for different components, this helps provide contrast. 

#### Successes
- The tool generated the model I wanted with 90% accuracy (estimate by me).
- I can further edit the model if I want to by simply clicking a link.

#### Shortcomings
- The model had to be guided to include all the needed associations that I stated I wanted. 
- The first answer wasn't a use-case diagram at all, rather a graph depicting the system.

#### Conclusion

Overall, the model that was generated was good. I was impressed by the AI's ability to make a graph that was very readable and understandable. After guiding it, the AI also included all the associations that I asked for. I would recommend this model, unfortunately the only caveat is that it costs to use.

---

## Overall Conclusion

Between the two models, the one that stood out to me was ChatGPT. The model it provided was very close to what I had hoped it would be, and the technology could definitely be used in situations where a UML use-case diagram needs to be generated.
