<script>
let nextUniversityId = 0;
let nextTeacherId = 0;
let nextStudentId = 0;

export default {
  data() {
    return {
      universities: [],
      teachers: [],
      students: [],

      newUniversityName: "",
      newUniversityCity: "",

      newTeacherName: "",
      newTeacherSubject: "",
      newTeacherUniversityId: null,

      newStudentName: "",
      newStudentGroup: "",
      newStudentUniversityId: null,

      selectedUniversityId: null,
      studentGroupFilter: ""
    }
  },

  methods: {
    addUniversity() {
      if (this.newUniversityName && this.newUniversityCity) {
        this.universities.push({
          id: nextUniversityId++,
          name: this.newUniversityName,
          city: this.newUniversityCity
        })
      }
      this.newUniversityName = ""
      this.newUniversityCity = ""
    },

    deleteUniversity(id) {
      this.universities = this.universities.filter(u => u.id !== id);
      this.students = this.students.filter(s => s.universityId !== id);
      this.teachers = this.teachers.filter(t => t.universityId !== id);
    },

    addTeacher() {
      if (this.newTeacherName && this.newTeacherSubject) {
        this.teachers.push({
          id: nextTeacherId++,
          name: this.newTeacherName,
          subject: this.newTeacherSubject,
          universityId: this.newTeacherUniversityId
        })
      }
      this.newTeacherName = ""
      this.newTeacherSubject = ""
      this.newTeacherUniversityId = null
    },

    deleteTeacher(id) {
      this.teachers = this.teachers.filter(t => t.id !== id)
    },

    addStudent() {
      if (this.newStudentName && this.newStudentGroup) {
        this.students.push({
          id: nextStudentId++,
          name: this.newStudentName,
          group: this.newStudentGroup,
          universityId: this.newStudentUniversityId
        })
      }
      this.newStudentName = ""
      this.newStudentGroup = ""
      this.newStudentUniversityId = null
    },

    deleteStudent(id) {
      this.students = this.students.filter(s => s.id !== id)
    },

    getUniversityName(id) {
      const u = this.universities.find(u => u.id === id)
      return u ? u.name : ""
    }
  }
}
</script>

<template>
  <div>
    <h2>Выбор университета</h2>

    <select v-model.number="selectedUniversityId">
      <option :value="null">Все</option>
      <option v-for="u in universities" :key="u.id" :value="u.id">
        {{ u.name }}
      </option>
    </select>

    <h2>Университеты</h2>
    <div v-for="u in universities" :key="u.id" class="card">
      {{ u.name }} ({{ u.city }})
      <button @click="deleteUniversity(u.id)">Удалить</button>
    </div>

    <input v-model="newUniversityName" placeholder="Название">
    <input v-model="newUniversityCity" placeholder="Город">
    <button @click="addUniversity">Добавить университет</button>


    <h2>Преподаватели</h2>
    <div v-for="t in teachers.filter(t =>  selectedUniversityId === null
    || t.universityId === selectedUniversityId)" :key="t.id" class="card">
      {{ t.name }} ({{ t.subject }}) — {{ getUniversityName(t.universityId) }}
      <button @click="deleteTeacher(t.id)">Удалить</button>
    </div>

    <input v-model="newTeacherName" placeholder="ФИО">
    <input v-model="newTeacherSubject" placeholder="Предмет">

    <select v-model.number="newTeacherUniversityId">
      <option disabled value="null">Выберите университет</option>
      <option v-for="u in universities" :key="u.id" :value="u.id">
        {{u.name}}
      </option>
    </select>

    <button @click="addTeacher">Добавить преподавателя</button>

    <h2>Студенты</h2>
    <select v-model="studentGroupFilter">
      <option :value = null>Все группы</option>
      <option v-for="s in students.filter(s =>  s.universityId === selectedUniversityId)" :key="s.id" :value="s.group">
        {{s.group}}
      </option>
    </select>
    <br>
    <div v-for="s in students.filter(s =>  (selectedUniversityId === null
    || s.universityId === selectedUniversityId) && (studentGroupFilter === null
    || s.group === studentGroupFilter))" :key="s.id" class="card">
      {{ s.name }} (группа {{ s.group }}) — {{ getUniversityName(s.universityId) }}
      <button @click="deleteStudent(s.id)">Удалить</button>
    </div>

    <input v-model="newStudentName" placeholder="ФИО">
    <input v-model="newStudentGroup" placeholder="Группа">

    <select v-model.number="newStudentUniversityId">
      <option disabled value="null">Выберите университет</option>
      <option v-for="u in universities" :key="u.id" :value="u.id">
        {{u.name}}
      </option>
    </select>

    <button @click="addStudent">Добавить студента</button>

  </div>
</template>

<style>
body {
  font-family: Stolzl, sans-serif;
  margin: 20px;
}

input, select {
  margin: 5px;
  padding: 5px;
}

button {
  margin: 5px;
  padding: 5px 10px;
}

.card {
  border: 1px solid #ccc;
  border-radius: 10px;
  padding: 10px;
  margin: 10px 0;
}
#app {
  text-align: left;
  margin: 0;
}
</style>