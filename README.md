[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/fdiUb9Ga)
import express from 'express'


const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const filepath = path.join(__dirname, "data.json");
const data = JSON.parse(fs.readFileSync(filepath, "utf-8"));



const app = express();
const PORT = 3000;

app.use(express.json());

app.get("/api/students", (req, res) => {
  res.json(data.students);
});
//level one 
app.get("/api/students/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const student = data.students.find(s => s.id === id);

  if (!student) {
    return res.status(404).json({ message: "Student not found" });
  }

  res.json(student);
});

app.get("/api/instructors", (req, res) => {
  res.json(data.instructors);
});

app.get("/api/instructors/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const instructor = data.instructors.find(i => i.id === id);

  if (!instructor) {
    return res.status(404).json({ message: "Instructor not found" });
  }

  res.json(instructor);
});

app.get("/api/enrollments", (req, res) => {
  res.json(data.enrollments);
});

app.get("/api/enrollments/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const enrollment = data.enrollments.find(e => e.id === id);

  if (!enrollment) {
    return res.status(404).json({ message: "Enrollment not found" });
  }

  res.json(enrollment);
});

app.get("/api/assignments", (req, res) => {
  res.json(data.assignments);
});

app.get("/api/assignments/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const assignment = data.assignments.find(a => a.id === id);

  if (!assignment) {
    return res.status(404).json({ message: "Assignment not found" });
  }

  res.json(assignment);
});

app.get("/api/grades", (req, res) => {
  res.json(data.grades);
});

app.get("/api/grades/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const grade = data.grades.find(g => g.id === id);

  if (!grade) {
    return res.status(404).json({ message: "Grade not found" });
  }

  res.json(grade);
});

// level two
app.get("/api/students/:id/enrollments", (req, res) => {
  const studentId = parseInt(req.params.id);

  const enrollments = data.enrollments.filter(
    e => e.studentId === studentId
  );

  res.json(enrollments);
});

app.get("/api/students/:id/courses", (req, res) => {
  const studentId = parseInt(req.params.id);

  const enrollments = data.enrollments.filter(
    e => e.studentId === studentId
  );

  const courses = enrollments.map(enrollment =>
    data.courses.find(course => course.id === enrollment.courseId)
  );

  res.json(courses);
});

app.get("/api/courses/:id/students", (req, res) => {
  const courseId = parseInt(req.params.id);

  const enrollments = data.enrollments.filter(
    e => e.courseId === courseId
  );

  const students = enrollments.map(enrollment =>
    data.students.find(student => student.id === enrollment.studentId)
  );

  res.json(students);
});

app.get("/api/instructors/:id/courses", (req, res) => {
  const instructorId = parseInt(req.params.id);

  const courses = data.courses.filter(
    course => course.instructorId === instructorId
  );

  res.json(courses);
});

app.get("/api/courses/:id/assignments", (req, res) => {
  const courseId = parseInt(req.params.id);

  const assignments = data.assignments.filter(
    assignment => assignment.courseId === courseId
  );

  res.json(assignments);
});

app.get("/api/enrollments/:id/grades", (req, res) => {
  const enrollmentId = parseInt(req.params.id);

  const grades = data.grades.filter(
    grade => grade.enrollmentId === enrollmentId
  );

  res.json(grades);
});

// level three

app.get("/api/students/:id/gpa", (req, res) => {
  const studentId = parseInt(req.params.id);

  const enrollments = data.enrollments.filter(
    e => e.studentId === studentId && e.grade !== null
  );

  if (enrollments.length === 0) {
    return res.json({ gpa: 0 });
  }

  const total = enrollments.reduce((sum, e) => sum + e.grade, 0);
  const gpa = total / enrollments.length;

  res.json({ gpa: gpa.toFixed(2) });
});

app.get("/api/courses/:id/average", (req, res) => {
  const courseId = parseInt(req.params.id);

  const enrollments = data.enrollments.filter(
    e => e.courseId === courseId && e.grade !== null
  );

  if (enrollments.length === 0) {
    return res.json({ average: 0 });
  }

  const total = enrollments.reduce((sum, e) => sum + e.grade, 0);
  const average = total / enrollments.length;

  res.json({ average: average.toFixed(2) });
});

app.get("/api/instructors/:id/students", (req, res) => {
  const instructorId = parseInt(req.params.id);

  const courses = data.courses.filter(
    c => c.instructorId === instructorId
  );

  const courseIds = courses.map(c => c.id);

  const enrollments = data.enrollments.filter(
    e => courseIds.includes(e.courseId)
  );

  const students = enrollments.map(e =>
    data.students.find(s => s.id === e.studentId)
  );

  res.json(students);
});

app.get("/api/students/:id/schedule", (req, res) => {
  const studentId = parseInt(req.params.id);

  const enrollments = data.enrollments.filter(
    e => e.studentId === studentId
  );

  const schedule = enrollments.map(e => {
    const course = data.courses.find(c => c.id === e.courseId);
    return {
      courseCode: course.code,
      courseName: course.name,
      schedule: course.schedule
    };
  });

  res.json(schedule);
});


app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
