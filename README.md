\# Data Description



This project uses a clinical dataset of patients undergoing \*\*CTI (cavotricuspid isthmus) ablation\*\* for typical atrial flutter.  

The dataset contains detailed demographic, clinical, procedural, and follow-up information used to model the risk of \*\*new-onset atrial fibrillation after CTI ablation\*\*.



Below is a description of the primary variables:



---



\## \*\*Patient Characteristics\*\*

\- \*\*id\*\* — Unique patient identifier  

\- \*\*CTIDate\*\* — Date of CTI ablation  

\- \*\*age\*\* — Age in years  

\- \*\*sex\*\* — Sex (0 = Male, 1 = Female)  

\- \*\*BMI\*\* — Body Mass Index  



---



\## \*\*Atrial Flutter Characteristics\*\*

\- \*\*AFL Duration: <3mo =1; 3-6mo =2; >6mo =3\*\* — Categorical duration of atrial flutter  

\- \*\*AFL Duration (mo)\*\* — Flutter duration in months  

\- \*\*DCCV date\*\* — Date of prior cardioversion  

\- \*\*CHA2DS2-VASc Score\*\* — Stroke-risk score including sex  

\- \*\*CHA2DS2-VASc w/o gender\*\* — Score excluding sex contribution  



---

Yes = 1, No = 0

\## \*\*Comorbidities\*\*

\- \*\*HTN\*\* — Hypertension (0/1)  

\- \*\*DM\*\* — Diabetes Mellitus (0/1)  

\- \*\*CVA\*\* — Prior stroke/TIA (0/1)  

\- \*\*CAD\*\* — Coronary artery disease (0/1)  

\- \*\*OSA\*\* — Obstructive sleep apnea (0/1)  

\- \*\*Hx Cardiac Surgery\*\* — History of cardiac surgery (0/1)  



---



\## \*\*Medication Use (Pre- or Post-CTI)\*\*

\- \*\*acei\*\* — ACE inhibitor use (0/1)  

\- \*\*MRA\*\* — Mineralocorticoid receptor antagonist use (0/1)  

\- \*\*Beta-blocker\*\* — Beta-blocker use (0/1)  

\- \*\*Hydral\*\* — Hydralazine (0/1)  

\- \*\*ISDN, ISMN\*\* — Nitrate therapy (0/1)  

\- \*\*CCB\*\* — Calcium channel blocker use (0/1)  

\- \*\*Statin\*\* — Statin use (0/1)  

\- \*\*Aspirin\*\* — Aspirin use (0/1)  

\- \*\*Anti-platelet\*\* — Non-aspirin antiplatelet use (0/1)  



---



\## \*\*Oral Anticoagulation\*\*

\- \*\*OAC Post-CTI\*\* — Whether the patient received anticoagulation after CTI (0/1)  

\- \*\*OAC Post-CTI: apix/riva/dabi/warf/lovenox\*\* — Encoded 1–5 by agent type  



---



\## \*\*Antiarrhythmic Drugs\*\*

\- \*\*AAD Post-CTI\*\* — Post-procedure antiarrhythmic use (0/1)  

\- \*\*AAD 1=amio, 2=sota, 3=flec, 4=dig\*\* — Antiarrhythmic type  

\- \*\*AAD use Pre-CTI (may be incomplete)\*\* — Prior antiarrhythmic use  



---



\## \*\*Echocardiographic Parameters\*\*

\- \*\*ttelevfpct\*\* — E velocity / A velocity ratio (%)  

\- \*\*lavolume\*\* — Left atrial volume  

\- \*\*Mitral Regurg\*\* — 0 = none, 1 = mild/moderate, 2 = moderate+  

\- \*\*Mitral Stenosis\*\* — 0 = none, 1 = mild/moderate, 2 = moderate+  

\- \*\*Hx MV surgery\*\* — History of mitral valve surgery  



---



\## \*\*Outcomes\*\*

\- \*\*newafibpostcti\*\* — \*Primary outcome\*: new atrial fibrillation after CTI ablation (0/1)  

\- \*\*afibdate\*\* — Date AF was first detected  

\- \*\*daystoafib\*\* — Days from CTI ablation to AF onset  



---



\## \*\*Procedural and Follow-Up Information\*\*

\- \*\*If AFib, PVI date\*\* — Date of pulmonary vein isolation  

\- \*\*If Afib, MAZE date\*\* — Date of MAZE procedure  

\- \*\*If Afib, DCCV date\*\* — Date of post-CTI cardioversion  

\- \*\*Cardiology Follow-up\*\* — Date of follow-up visit  

\- \*\*lastencounterdate\*\* — Last recorded encounter  

\- \*\*Last rhythm check method\*\* — 0 = ECG, 1 = Holter/MCOT, 2 = ILR, 3 = Pacemaker/ICD  

\- \*\*Last rhythm check\*\* — Date of last rhythm monitoring  



---



\## \*\*Safety Outcomes\*\*

\- \*\*Death date\*\* — Date of death (if applicable)  

\- \*\*Death Cause\*\* — Cause of death  

\- \*\*Procedure Complication\*\* — Any intraprocedural complication (0/1)  

\- \*\*Procedural complications details\*\* — Text description (e.g., hematoma, perforation, pseudoaneurysm, stroke)  

\- \*\*Long-term Complication\*\* — Any post-procedure complication (0/1)  

\- \*\*Long Term complication details\*\* — Free-text details  



---



\## \*\*Administrative Variables\*\*

\- \*\*Outside Referral\*\* — Patient referred from external institution (0/1)



---



This dataset supports modeling of \*\*post-CTI atrial fibrillation risk\*\*, enabling multivariate regression, cross-validation, threshold optimization, and individualized risk prediction.



