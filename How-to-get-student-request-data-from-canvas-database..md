First, we need the information about how many teachers are enrolled in these two class. From the table “requests_16FMISY261” and “requests_16FMISY262”, we know the course_id of these two courses are “250000001331906” and “250000001328693”. Therefore, using these two course_id, we can find teachers’ user_id in these two courses from table “enrollment_dim”.
    
    SELECT course_id, user_id FROM enrollment_dim
    where type = 'TeacherEnrollment' and course_id in (250000001331906, 250000001328693);

The result is shown in the following table:
