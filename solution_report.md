# Part 4: AI Solution Design for a Business Problem
## Task 1: Choose a Business Domain

The selected business domain was agriculture and sustainability, with a focus on carbon restoration projects and carbon credit reporting.

This domain was chosen because carbon restoration projects need regular monitoring to show that restoration activities are progressing properly. These projects are also linked to carbon credits, where monitoring evidence is important for reporting and verification.

An AI-based solution can help by using satellite imagery and remote sensing data to support faster and more consistent project monitoring.


## Task 2: Define the Business Problem

The business problem selected was monitoring carbon restoration projects to support carbon credit reporting and verification.

In these projects, progress needs to be checked regularly. This includes monitoring plant health, plant mortality, vegetation growth, and possible leakage outside the project area.

The main users of this solution would be project teams, field officers, sustainability managers, carbon project developers, and reporting teams.

Currently, monitoring is often done through manual field visits, photos, reports, and periodic satellite image review. This process can take time and may not always be consistent across different project locations.

The main limitation of the current process is that plant health, mortality, leakage, and restoration progress can be difficult to track quickly and consistently when many project sites are involved. This can also make carbon credit reporting slower and more difficult.


## Task 3: Identify the AI Task Type

The AI task type selected was image classification.

This task type was suitable because satellite imagery and remote sensing data can be used to classify carbon restoration project areas into different conditions. For example, an area can be classified as healthy vegetation, plant stress, high plant mortality, or possible leakage risk.

This is useful from a business perspective because carbon restoration projects depend on regular monitoring, verification, and reporting. If project conditions are identified earlier, project teams can take action faster and maintain better evidence for carbon credit reporting.


## Task 4: Data Requirement Plan

The main data required for this solution would be satellite imagery and remote sensing data from carbon restoration project areas.

The data would be mostly unstructured because satellite images are image data. Some structured data should also be included, such as project location, project boundary, planting date, species type, rainfall, and field inspection records.

The input features would include satellite images, vegetation index values, image dates, project area boundaries, and field observations. These features should help the model understand plant health, vegetation growth, plant mortality, and possible leakage.

The target labels would be project condition classes such as healthy vegetation, plant stress, high plant mortality, and possible leakage risk.

Data should be collected from satellite platforms, drone images, field surveys, and project monitoring records. Field teams should help label the data by checking sample locations and confirming the actual condition on the ground.

Some data quality risks may include cloudy satellite images, low image resolution, incorrect labels, missing field records, and seasonal changes in vegetation. These issues should be checked before the data is used for model training.

Image classification was selected because the main goal is to understand the condition of a project area from image data. The model does not need to locate every individual plant, so object detection was not required.


## Task 5: Model Recommendation

A transfer learning model using a CNN-based architecture would be suitable for this solution.

This model would be appropriate because the main input data is satellite imagery and remote sensing images. CNN-based models are useful for image data because they can learn visual patterns such as vegetation cover, plant stress, gaps in growth, and changes in project areas.

Transfer learning should be used because carbon restoration image data may be limited in the beginning. A pre-trained image model can be adapted to the project dataset instead of training a model from zero.

The model output would classify project areas into condition classes.
This approach would help project teams review large project areas more efficiently and support better carbon credit monitoring and reporting.


## Task 6: Evaluation Plan

The solution would be evaluated using both technical metrics and business KPIs.

Technical metrics would include accuracy, precision, recall, and F1-score. Recall would be important because the model should not miss high-risk areas such as plant mortality, poor plant health, or possible leakage outside the project boundary.

Business KPIs would include reduction in manual monitoring time, faster identification of high-risk project sites, fewer unnecessary field visits, improved reporting readiness, and better support for carbon credit verification.

Possible failure cases may include cloudy satellite images, poor image resolution, seasonal changes, incorrect field labels, and mixed vegetation areas that are difficult to classify.

Human review should be included before important decisions are made. Field teams or project experts should check high-risk and uncertain predictions through field visits or ground-truth records. This would help confirm the model output before it is used for carbon credit monitoring or reporting.


## Task 7: Responsible AI Considerations

Responsible AI is important because the model output may support carbon restoration monitoring and carbon credit reporting.

Bias in data may occur if the model is trained only on certain regions, seasons, vegetation types, or satellite image conditions. This could make the model less reliable for other project sites.

Incorrect predictions may also create business risks. For example, a healthy area may be marked as high risk, or a high-mortality area may be missed. This could affect field planning, monitoring cost, and carbon credit reporting.

Privacy concerns should be considered if drone images, field records, land ownership details, or project boundary information include sensitive data.

There should not be full over-reliance on AI. The model should be used as a decision-support tool, not as the final authority for carbon credit claims.

Human oversight should be included for uncertain predictions, high-risk areas, and reports used for verification. Mitigation steps should include field validation, regular model review, updated training data, and clear documentation of model limitations.


## Task 8: Final Solution Summary

The proposed solution is an AI-based monitoring system for carbon restoration projects and carbon credit reporting.

The main problem is that project teams need to monitor plant health, plant mortality, vegetation growth, and possible leakage across many project sites. Manual monitoring takes time and will not give a regular view of all locations.

The proposed AI solution would use satellite imagery, remote sensing data, and field records to classify project areas into different condition categories. These categories may include healthy vegetation, plant stress, high plant mortality, and possible leakage risk.

The required data would include satellite images, vegetation index values, project boundaries, image dates, planting records, rainfall data, and field inspection records.

A transfer learning model using a CNN-based architecture would be recommended because the main input is image data. Transfer learning should help when project-specific labelled data is limited.

The expected business impact would include faster identification of high-risk areas, reduced manual monitoring effort, fewer unnecessary field visits, improved reporting readiness, and better support for carbon credit verification.

The main risks include biased training data, incorrect predictions, cloudy or low-quality images, privacy concerns, and over-reliance on AI. These risks should be reduced through field validation, human review, regular model updates, and clear documentation of model limitations.


