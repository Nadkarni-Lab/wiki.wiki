### The Five Question Framework to Determine if You Have a Good AI/ML Idea 
Courtesy of Pierre Elias

Example Question:
The baseline prevalence of xxx is 1 in 500, and yet we only have 200 pts diagnosed at our hospital, thus we believe it is underdiagnosed. So, could we use ECG/CXR/ or other forms of cheap, common imaging to find patients with undiagnosed HOCM? 
 
The Framework: 
1. Can the machine learning model give you an answer that will change your clinical management in a clear, obvious, and easy to agree upon way? Would an Odds Ratio of 5 be good enough? 
If model flags patient as positive, easy next step = echo/MRI and then clear impact if patient has disease as needs therapeutic management 
Prevalence is 0.2% x Odds Ratio of 5.0 = PPV of 1% 
    - Post-test probability calculator 
    - Would you send 100 people for an echo to find one HOCM patient?  
    - Well is there a subset population where the prevalence is higher? 
    - Is the PPV good enough when you account for prevalence? 
    - Is there another, larger bucket of disease (like just severe LVH)?  
    - Numerator and Denominator both matter 
2. Do you have high dimensional data (unstructured notes, imaging, genetics, or complex time-series high volume tabular data) that are being underutilized and can help you decide?  
    - ECG/CXRs/CT  
3. Do you have labels (gold standard answers to the question you care about)? 
    - There are a lot of people with ECG/CXR/CT scan and also have echo  
4. Do we have lots of positive cases?  
    - Rough rule of thumb = 1000 unique positive cases  
    - Historic data can help, but make sure trends haven't changed  
5. Would you trust the algorithm?  
    - Low risk makes it easy 
    - Sending someone for an echo is relatively low risk  
    - High risk can work to provide a frame of reference 
    - Example: Donor call is hard and you turn down lots of hearts because they’re not perfect. Could you tell me how good a match this heart is for this patient, and based off historic data how likely am I to see a better heart for this pt in next 2 weeks? 
    - Think about machine learning about being a decision making aid 
    - Output doesn’t have to be binary (can give you output that says 20% risk, etc) 

### Planning an analysis
We start new projects by devising an analysis plan. Depending on your role within the lab, and the type of project, you may do this alone, in lab meeting, or in a one-on-one with Dr. Nadkarni.
The Analysis Plan will take shape something like this:
1. What questions do I want to answer? What is the motivation for these questions?
2. What data will I need to answer these questions? Can I use available software, or might I need to develop a new algorithm?
3. Devise a simple pilot experiment or proof-of-concept study.
4. Think about the steps required to answer your questions. Have a one-sentence plan for each stage of the analysis. 
5. Think about how you will test for significance/evaluate the model BEFORE you run a test.
6. Think about what you will do if each step works or doesn’t work. What follow-up analyses could you try if something fails? What secondary analyses might be exciting if something works?
7. Plan out a rough timeline. This should be as realistic as possible, not as optimistic as possible. Factor in time for analyses to fail. 
8. Schedule a lab meeting presentation slot to describe your analysis plan to everyone. 
9. Type up a one-page analysis plan. Save it to the project onedrive. Discuss it with Dr. Nadkarni at your next one-on-one. 

Congratulations, you can start work on your new idea!