## Eraser

I searched online and found the most popular tool for creating a use-case diagram: Eraser. Eraser is easy to use - it is browser-based and supports creation of models using natural language. Since it's also the first result that appears in Google when you search "best ai tool for generating sequence diagrams", I believe it's also widely used. Therefore I decided to try it.

### Prompts Used

1. **Generate a "start ride" sequence model based on the following system. Make sure that the model has at least one, ideally two frames (opt, alt, loop) in it**
***[pasted GitHub repo wiki system description here]*.”**

Erased AI then asked me some clarifying questions:
1. Could you describe the exact sequence of interactions and messages that occur from the moment a rider initiates the 'start ride' process until the scooter status changes to 'inUse'? 

Answer: The rider authenticates in the app, then payment authorization is checked and if authorization is received the scooter is unlocked and then the ride is started with scooter status becoming "inUse".

2. Are there specific alternative flows or exceptional conditions during the 'start ride' process that should be captured in the sequence model, such as failed unlock attempts or unavailable scooters?

Answer: In order to start the ride, the user needs to be authenticated and if that process fails, the app should request reauthentication and not continue until it is successful.

3. Should the sequence model focus solely on rider interactions during the 'start ride' use case, or include system components like the mobile app, scooter hardware, and backend services? 

Answer: The question gave two options to choose from, "Rider interaction only" and "Include system components as well", of which the latter was chosen.

4. Are there any timing or loop behaviors (e.g., retrying unlock requests, polling for scooter status updates) that should be represented in the sequence diagram?

Answer: The system should poll the scooter to make sure that it is actually unlocked before telling the rider their ride has started.

2. **Don't include the scooter selection part, assume that part has already been done (for example the user scanned qr code on scooter and then app open the rest of the dialogue and process).**

3. **The map service does nothing now, remove it from the diagram. Also merge the scooter and Scooter Hardware actors/objects as they aren't separate.**

4. **Assume unlock can't fail and the loop for checking it will eventually succeed. There are currently too many frames and that one isn't needed.**

### Assessment

Eraser added the expected actors and connections to the diagram and after corrections didn't include any extra information, though it did require extra prompts to remove for example the unmentioned scooter locating and selecting part. The sequence diagram uses frames correctly and the overall logic flow is clear and as expected.

#### Successes
- The tool generated a good first draft of the would-be sequence diagram. It had the required actors, connections and alternate conditions covered.
- Possibility to further edit the model.

#### Shortcomings
- The tool's free version has very limited "AI credits" on the free version, I could only make up to 4 clarifying edit prompts.

#### Conclusion

Eraser proved to be a good tool for generating a sequence diagram. The end result was similar to what was manually made by the team and was of high quality. I liked the approach where it asked me clarifying questions for generating the model (like a human would), especially the part about only modelling actors or the whole system, as that could have been a major issue needing several limited edit prompts.

## ChatGPT 

The second model I decided to try out was ChatGPT. ChatGPT includes a plugin called Diagrams: Flowcharts & Mindmaps, which is specifically made to generate diagrams from natural language input. The plugin uses the application blocksandarrows to generate the diagrams. ChatGPT itself is extremely popular and with a dedicated plugin I chose to try it because a lot of people could use it.

### Prompts Used

1. **Generate a "start ride" sequence model based on the following system. Make sure that the model has at least one, ideally two frames (opt, alt, loop) in it**
***[pasted GitHub repo wiki system description here]*.”**

2. **Please draw the actual diagram for me**

3. **Can you actually visually generate the diagram yourself?**

4. **There is no need to consider the process of locating scooter, you can assume that the rider has found one and for example scanned its QR code. Also, when starting ride there is no location validation, that is only at the end. Finally, add a part where authentication is required to start the whole process.**

5. **You have given me text again, generate the visual diagram again as you did earlier.**

### Assessment

ChatGPT was having difficulties generating diagrams, preferring to generate text-based UML unless instructed clearly otherwise, sometimes requiring multiple requests to generate the expected image. The diagrams it did create were terrible with many spelling mistakes and even logical issues like app requesting the scooter (not the server) to authenticate the rider. Sometimes direction arrows were missing from lines and other visual errors occurred as well. The diagram generated was not even suitable as a starting point at it would be better to start from scratch than use it.

#### Successes
- The tool did eventually generate something looking like an appropriate sequence diagram and the actors were correctly identified and presented

#### Shortcomings
- The tool was slow due to me not being a paid user
- Several times the tool would give me text-based output despite clear requests for image diagrams, which it could create.
- The diagram was extremely faulty and it would likely have taken longer to fix everything through follow-up prompts than making the entire diagram manually.

#### Conclusion

Overall, the model and especially visual diagram generated were terrible. The tool made many mistakes without extreme levels of guidance and even made actual spelling mistakes despite (presumably) taking its text from the given system description.

---

## Overall Conclusion

Between the two models, the far better one was Eraser. It made a coherent starting diagram and responded well to following edit prompts. ChatGPT was by comparison ineffective, so despite Eraser realistically being a paid tool, I would still certainly use it over ChatGPT.
