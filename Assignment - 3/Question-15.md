# Question 15 – Student Course Enrollment

## Question

Insert the listed students, courses, and enrollments into the existing tables. The enrollment status has a default value of `Active`, so do not include it in the insert.

Students:

| student_id | student_name | email | age |
|---:|---|---|---:|
| 501 | Arun Prakash | arun@example.com | 20 |
| 502 | Kavya Devi | kavya@example.com | 19 |
| 503 | Rohit Kumar | rohit@example.com | 21 |

Courses:

| course_id | course_name | duration_months |
|---:|---|---:|
| 601 | Python Programming | 6 |
| 602 | Data Science | 8 |

Enrollments:

| enrollment_id | student_id | course_id |
|---:|---:|---:|
| 701 | 501 | 601 |
| 702 | 502 | 601 |
| 703 | 503 | 602 |

## Answer

Insert the parent rows first so the enrollment foreign keys refer to existing students and courses:

```sql
INSERT INTO students (student_id, student_name, email, age)
VALUES
    (501, 'Arun Prakash', 'arun@example.com', 20),
    (502, 'Kavya Devi', 'kavya@example.com', 19),
    (503, 'Rohit Kumar', 'rohit@example.com', 21);

INSERT INTO courses (course_id, course_name, duration_months)
VALUES
    (601, 'Python Programming', 6),
    (602, 'Data Science', 8);

INSERT INTO enrollments (enrollment_id, student_id, course_id)
VALUES
    (701, 501, 601),
    (702, 502, 601),
    (703, 503, 602);
```
