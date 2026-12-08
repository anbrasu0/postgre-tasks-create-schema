-- TASK 3: CREATE A COLLEGE SCHEMA

-- Create schema
CREATE SCHEMA IF NOT EXISTS college;

-- Create students table
CREATE TABLE college.students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INT CHECK (age >= 16)
);

-- Create courses table
CREATE TABLE college.courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL,
    credits INT CHECK (credits > 0)
);

-- Create enrollments table
CREATE TABLE college.enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_date DATE DEFAULT CURRENT_DATE,

    FOREIGN KEY (student_id)
        REFERENCES college.students(student_id),

    FOREIGN KEY (course_id)
        REFERENCES college.courses(course_id),

    UNIQUE (student_id, course_id)
);

-- Display created tables
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'college'
ORDER BY table_name;



