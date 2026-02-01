# note-app
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Notes App</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f2f2f2;
    }

    .container {
      width: 360px;
      margin: 60px auto;
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px gray;
      text-align: center;
    }

    input {
      width: 90%;
      padding: 8px;
      margin-bottom: 10px;
    }

    button {
      padding: 8px 15px;
      cursor: pointer;
    }

    ul {
      list-style: none;
      padding: 0;
    }

    li {
      background: #eaeaea;
      margin: 5px 0;
      padding: 8px;
      display: flex;
      justify-content: space-between;
      border-radius: 5px;
    }
  </style>
</head>

<body>

  <div class="container">
    <h2>📝 Notes App</h2>

    <input type="text" id="noteInput" placeholder="Enter your note">
    <br>
    <button onclick="addNote()">Add Note</button>

    <ul id="notesList"></ul>
  </div>

  <script>
    let notes = JSON.parse(localStorage.getItem("notes")) || [];

    function displayNotes() {
      const list = document.getElementById("notesList");
      list.innerHTML = "";

      notes.forEach((note, index) => {
        const li = document.createElement("li");
        li.innerHTML = `
          ${note}
          <button onclick="deleteNote(${index})">❌</button>
        `;
        list.appendChild(li);
      });
    }

    function addNote() {
      const input = document.getElementById("noteInput");
      const noteText = input.value.trim();

      if (noteText === "") return;

      notes.push(noteText);
      localStorage.setItem("notes", JSON.stringify(notes));
      input.value = "";
      displayNotes();
    }

    function deleteNote(index) {
      notes.splice(index, 1);
      localStorage.setItem("notes", JSON.stringify(notes));
      displayNotes();
    }

    displayNotes();
  </script>

</body>
</html>
