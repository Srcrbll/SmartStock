<script>
  // ADD CARD
    $(document).on('click', '.add-card-btn', function() {
        const taskText = prompt("Enter task name:");
        if (taskText) {
            const newCard = <div class="task-card"><span class="card-text">${taskText}</span><span class="del-card-btn">&times;</span></div>;
            $(this).closest('.card').find('.task-list').append(newCard);
        }
    });
</script>
