`import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

/**
 * Created by Shannon,cheng on 16/9/4.
 */
public class List2MapTest {

    public static void main(String[] args) {

        List<Student> students = new ArrayList<>();

        for (int i = 0; i < 10; i++) {
            if (i % 2 == 0) {
                Student student = new Student("one", "name" + i);
                students.add(student);
            } else {
                Student student = new Student("two", "name" + i);
                students.add(student);
            }
        }

        Map<String, List<Student>> classStudents =
                students.parallelStream().collect(Collectors.groupingBy(Student::getClassName));

        classStudents.forEach((k, v) -> {

            System.out.println("className: " + k);
            v.forEach(student -> System.out.print(student.getName() + " ; "));
            System.out.println();

        });
    }

    static class Student {

        private final String className;
        private final String name;

        public Student(String className, String name) {
            this.className = className;
            this.name = name;
        }

        public String getClassName() {
            return className;
        }

        public String getName() {
            return name;
        }
    }
}
`