Courtesy of Pierre Elias

Example Question:
The baseline prevalence of xxx is 1 in 500, and yet we only have 200 pts diagnosed at our hospital, thus we believe it is underdiagnosed. So, could we use ECG/CXR/ or other forms of cheap, common imaging to find patients with undiagnosed HOCM? 
 
The Framework: 
1. Can the machine learning model give you an answer that will change your clinical management in a clear, obvious, and easy to agree upon way? Would an Odds Ratio of 5 be good enough? 
If model flags patient as positive, easy next step = echo/MRI and then clear impact if patient has disease as needs therapeutic management 
Prevalence is 0.\2% x Odds Ratio of 5.\0 = PPV of 1% 
    - Post-test probability calculator 
    - Would you send 100 people for an echo to find one HOCM patient?  
    - Well is there a subset population where the prevalence is higher? 
    - Is the PPV good enough when you account for prevalence? 
    - Is there another, larger bucket of disease (like just severe LVH)?  
    - Numerator and Denominator both matter 
 
2.Do you have high dimensional data (unstructured notes, imaging, genetics, or complex time-series high volume tabular data) that are being underutilized and can help you decide?  
    - ECG/CXRs/CT  
  
3.Do you have labels (gold standard answers to the question you care about)? 
    - There are a lot of people with ECG/CXR/CT scan and also have echo  
  
4.Do we have lots of positive cases?  
    - Rough rule of thumb = 1000 unique positive cases  
    - Historic data can help, but make sure trends haven't changed  
  
5.Would you trust the algorithm?  
    - Low risk makes it easy 
    - Sending someone for an echo is relatively low risk  
    - High risk can work to provide a frame of reference 
    - Example: Donor call is hard and you turn down lots of hearts because they’re not perfect. Could you tell me how good a match this heart is for this patient, and based off historic data how likely am I to see a better heart for this pt in next 2 weeks? 
    - Think about machine learning about being a decision making aid 
    - Output doesn’t have to be binary (can give you output that says 20% risk, etc) 
