

| Step                                  | Description                                                                                             |
|---------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Prepare prompts**                   | Create a diverse set of input prompts likely to result in each potential harm identified in the system.  |
| **Generate output**                   | Submit the prepared prompts to the system and retrieve the generated output.                             |
| **Measure harmful results**           | Apply pre-defined criteria to evaluate the generated output, categorizing it based on potential harm level. |
| **Document and share results**        | Document the results of the measurement process and share them with stakeholders.                         |
| **Manual testing**                    | Start with manual testing to validate criteria and consistency before moving to automated testing.         |
| **Automate testing**                  | Develop an automated solution for testing with a larger volume of input cases, possibly using a classification model. |
| **Periodic manual validation**        | Periodically perform manual testing to validate new scenarios and ensure the automated solution's accuracy. |

This table summarizes the steps involved in measuring potential harms in a generative AI system, from preparing input prompts to implementing automated testing and periodic validation. Each step contributes to evaluating and mitigating harmful outputs effectively.