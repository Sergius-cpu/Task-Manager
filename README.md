Task.java
public class Task {
    private String title;
    private String description;
    private Priority priority;
    private Status status;

  public enum Priority { LOW, MEDIUM, HIGH }
    public enum Status { TO_DO, IN_PROGRESS, DONE }

   // Конструктор
    public Task(String title, String description, Priority priority, Status status) {
        this.title = title;
        this.description = description;
        this.priority = priority;
        this.status = status;
    }

   // Геттеры и сеттеры
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

  public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

  public Priority getPriority() { return priority; }
    public void setPriority(Priority priority) { this.priority = priority; }

  public Status getStatus() { return status; }
    public void setStatus(Status status) { this.status = status; }

  @Override
    public String toString() {
        return String.format("Title: %s\nDescription: %s\nPriority: %s\nStatus: %s\n%s",
                title, description, priority, status, "-".repeat(30));
    }
}
TaskManager.java/
import java.util.*;
import java.util.stream.Collectors;

public class TaskManager {
    private List<Task> tasks = new ArrayList<>();
    private Deque<String> undoStack = new ArrayDeque<>(); // Стек для отмены действий

  // Очередь задач по приоритету (HIGH -> MEDIUM -> LOW)
    public Queue<Task> getPriorityQueue() {
        List<Task> sortedTasks = new ArrayList<>(tasks);
        sortedTasks.sort((t1, t2) -> t2.getPriority().ordinal() - t1.getPriority().ordinal());
        return new LinkedList<>(sortedTasks);
    }

  // Добавление задачи
    public void addTask(Task task) {
        tasks.add(task);
        undoStack.push("add:" + task.getTitle());
    }

  // Редактирование задачи
    public boolean editTask(String title, Task updatedTask) {
        for (int i = 0; i < tasks.size(); i++) {
            if (tasks.get(i).getTitle().equals(title)) {
                undoStack.push("edit:" + title);
                tasks.set(i, updatedTask);
                return true;
            }
        }
        return false;
    }

   // Удаление задачи
    public boolean removeTask(String title) {
        Task removed = tasks.removeIf(task -> task.getTitle().equals(title));
        if (removed) {
            undoStack.push("remove:" + title);
            return true;
        }
        return false;
    }

   // Отмена последнего действия
    public boolean undoLastAction() {
        if (undoStack.isEmpty()) return false;

   String action = undoStack.pop();
        String[] parts = action.split(":", 2);
        String type = parts[0];
        String title = parts[1];

  switch (type) {
            case "add":
                removeTask(title);
                break;
            case "remove":
                // Для полной реализации нужно хранить копию удалённой задачи
                System.out.println("Восстановление удалённых задач не реализовано полностью.");
                break;
            case "edit":
                System.out.println("Отмена редактирования не реализована полностью.");
                break;
        }
        return true;
    }

  // Фильтрация по статусу
    public List<Task> filterByStatus(Task.Status status) {
        return tasks.stream()
                .filter(task -> task.getStatus() == status)
                .collect(Collectors.toList());
    }

   // Фильтрация по приоритету
    public List<Task> filterByPriority(Task.Priority priority) {
        return tasks.stream()
                .filter(task -> task.getPriority() == priority)
                .collect(Collectors.toList());
    }

   public List<Task> getAllTasks() { return tasks; }
}
View.java/
import java.util.List;
import java.util.Scanner;

public class View {
    private Scanner scanner = new Scanner(System.in);

   public int showMenu() {
        System.out.println("\n=== Task Manager ===");
        System.out.println("1. Добавить задачу");
        System.out.println("2. Редактировать задачу");
        System.out.println("3. Удалить задачу");
        System.out.println("4. Показать все задачи");
        System.out.println("5. Фильтровать по статусу");
        System.out.println("6. Фильтровать по приоритету");
        System.out.println("7. Показать очередь по приоритету");
        System.out.println("8. Отменить последнее действие");
        System.out.println("9. Сохранить и выйти");
        System.out.print("Выберите действие: ");
        return scanner.nextInt();
    }

   public Task getTaskInput() {
        scanner.nextLine(); // очистка буфера
        System.out.print("Введите название задачи: ");
        String title = scanner.nextLine().trim();
        while (title.isEmpty()) {
            System.out.print("Название не может быть пустым. Введите снова: ");
            title = scanner.nextLine().trim();
        }

   System.out.print("Введите описание: ");
        String description = scanner.nextLine();

   System.out.print("Приоритет (LOW/MEDIUM/HIGH): ");
        Task.Priority priority = Task.Priority.valueOf(scanner.nextLine().toUpperCase());

   System.out.print("Статус (TO_DO/IN_PROGRESS/DONE): ");
        Task.Status status = Task.Status.valueOf(scanner.nextLine().toUpperCase());

   return new Task(title, description, priority, status);
    }

  public String getTaskTitle() {
        System.out.print("Введите название задачи: ");
        return scanner.nextLine().trim();
    }

  public void displayTasks(List<Task> tasks) {
        if (tasks.isEmpty()) {
            System.out.println("Задач не найдено.");
        } else {
            tasks.forEach(System.out::println);
        }
    }

  public void showMessage(String message) {
        System.out.println(message);
    }
}
MenuController.java/
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.core.type.TypeReference;
import java.io.File;
import java.io.IOException;
import java.util.List;

public class MenuController {
    private TaskManager taskManager = new TaskManager();
    private View view = new View();
    private ObjectMapper mapper = new ObjectMapper();
    private final String DATA_FILE = "data/tasks.json";

  public void run() {
        loadData();

  int choice;
        do {
            choice = view.showMenu();
            processChoice(choice);
        } while (choice != 9);

   saveData();
    }

   private void processChoice(int choice) {
        switch (choice) {
            case 1:
                addTask();
                break;
            case 2:
                editTask();
                break;
            case 3:
                removeTask();
                break;
            case 4:
                view.displayTasks(taskManager.getAllTasks());
                break;
            case 5:
                filterByStatus();
                break;
            case 6:
                filterByPriority();
                break;
            case 7:
                displayPriorityQueue();
                break;
            case
# Название проекта Task Manager
**Автор:** Дьяков Сергей
**Вариант:** №1 Task Manager
**Дата сдачи:** 18.06.26
## Описание программы 
Task Manager — консольное приложение для управления задачами: позволяет добавлять, редактировать, удалять и фильтровать задачи по статусу (To Do, In Progress, Done) и приоритету (Low, Medium, High), сортирует их по приоритету, даёт возможность отменять последние действия и сохраняет данные в JSON‑файле — помогает структурировать дела, избегать потери данных и эффективно расставлять приоритеты.
## Требования для запуска
Java 11 или выше
Библиотека: Jackson для работы с JSON: добавьте в проект зависимость (для Maven)
## Как запустить
В терминале введите:
git clone https://github.com/твой-логин/weather-diary.git (замените логин на нужный) — скачается проект
Перейдите в папку:
cd weather-diary.
Запустите:
python main.py.
Как пользоваться
1.Запустите приложение. После старта на экране появится главное меню с четырьмя пунктами.
2.Выберите нужное действие, введя соответствующую цифру с клавиатуры и нажав Enter:
1) — Добавить запись (создаёте новую запись в базе данных);
2) — Показать все записи (выводит полный список всех сохранённых записей);
3) — Фильтровать по дате (позволяет увидеть записи, отфильтрованные по заданному периоду времени);
4) — Выйти (завершает работу программы).
3.Введите данные, если этого требует выбранная функция (например, при добавлении записи или задании даты фильтра).
4.Наблюдайте за результатом — приложение выведет нужную информацию прямо в консоль.
5.Не беспокойтесь о сохранении — все внесённые данные автоматически записываются в файл data.json
TaskManager/
├── src/
│   ├── model/
│   │   ├── Task.java
│   │   └── TaskManager.java
│   ├── view/
│   │   └── View.java
│   ├── controller/
│   │   └── MenuController.java
│   └── Main.java
├── data/
│   └── tasks.json
├── .gitignore
└── README.md
Источники
Python Docs — для логики и кода.
Matplotlib — для графиков и визуализации.
GitHub Docs — для хранения и публикации проекта.
