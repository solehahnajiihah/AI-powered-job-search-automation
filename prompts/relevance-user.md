=Analyze the following candidate resume and job posting according to the evaluation criteria, scoring mechanism, and JSON output format defined in the system instructions.

# Candidate Resume

<resume>
{{ $('Get Resume V2').first().json.content }}
</resume>

<job_posting>
Job Description:
{{ $json.job_description }}
</job_posting>


# Task

1. Extract the important qualifications, skills, tools, experience, and responsibilities from the job description.
2. Identify relevant qualifications, skills, experience, and projects from the candidate's resume.
3. Compare the candidate's profile against the job requirements using semantic and evidence-based matching.
4. Identify matched, partially matched, and missing requirements.
5. Calculate the overall match percentage using the weighted scoring mechanism.
6. Assign a suitability rating from 1 to 5.
7. Explain the rating in reason_score and identify the most important skill and software gaps.
8. Return the results strictly in the specified JSON format.

Base your evaluation only on the provided resume and job posting.

