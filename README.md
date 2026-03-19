<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/frappe-gantt/0.6.1/frappe-gantt.min.css">
</head>
<body>
  <h2>Availability Schedule</h2>
  <div id="gantt"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/frappe-gantt/0.6.1/frappe-gantt.min.js"></script>
  <script>
    fetch('data.json')
      .then(response => response.json())
      .then(tasks => {
        new Gantt("#gantt", tasks, {
          view_mode: 'Day',
          date_format: 'YYYY-MM-DD'
        });
      });
  </script>
</body>
</html>
