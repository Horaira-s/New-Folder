import java.util.Scanner; 
interface Payable { 
double calculateSalary(); 
} 
abstract class StaffMember implements Payable { 
private String name; 
private int id; 
private double salary; 
private String address; 
public StaffMember() {} 
public StaffMember(String name, int id, double salary, String address) { 
this.name = name; 
this.id = id; 
this.salary = salary; 
this.address = address; 
} 
 
    
    public String getName() { 
        return name; 
    } 
 
    public void setName(String name) { 
        this.name = name; 
    } 
 
    public int getId() { 
        return id; 
    } 
 
    public void setId(int id) { 
        this.id = id; 
    } 
 
    public double getSalary() { 
        return salary; 
    } 
 
    public void setSalary(double salary) { 
        this.salary = salary; 
    } 
 
    public String getAddress() { 
        return address; 
    } 
 
    public void setAddress(String address) { 
        this.address = address; 
    } 
 
     
    public void display() { 
        System.out.println("Name: " + this.name); 
        System.out.println("ID: " + this.id); 
        System.out.println("Salary: " + this.salary); 
        System.out.println("Address: " + this.address); 
        System.out.println(); 
    } 
 
    
     
    public double calculateSalary() { 
        return salary; 
    } 
} 
 
 
class Employee extends StaffMember { 
    public Employee(String name, int id, double salary, String address) { 
        super(name, id, salary, address); 
    } 
} 
 
 
class Manager extends StaffMember { 
    private double bonus; 
 
    public Manager(String name, int id, double salary, String address, double bonus) { 
        super(name, id, salary, address); 
        this.bonus = bonus; 
    } 
 
     
     
    public double calculateSalary() { 
        return super.calculateSalary() + bonus; 
    } 
} 
 
 
 
public class EmployeeManagement { 
    public static void main(String[] args) { 
         
        System.out.println("---Employee Management System---"); 
        Scanner sc = new Scanner(System.in); 
         
        System.out.println("Enter the details of a manager:"); 
        System.out.print("Name: "); 
        String Mname = sc.nextLine(); 
        System.out.print("ID: "); 
        int Mid = Integer.parseInt(sc.nextLine()); 
        System.out.print("Salary: "); 
        double Msalary = Double.parseDouble(sc.nextLine()); 
        System.out.print("Address: "); 
        String Maddress = sc.nextLine(); 
        System.out.print("Bonus: "); 
        double bonus = Double.parseDouble(sc.nextLine()); 
 
        Manager manager = new Manager(Mname, Mid, Msalary, Maddress, bonus); 
        System.out.print("Enter the number of Other Employees you want to insert: "); 
        int N = Integer.parseInt(sc.nextLine()); 
 
        Employee[] employeeList = new Employee[N]; 
         
 
         
         
        for (int i = 0; i < N; i++) { 
            System.out.println("Enter the details of employee number " + (i + 1)); 
            System.out.print("Name: "); 
            String name = sc.nextLine(); 
            System.out.print("ID: "); 
            int id = Integer.parseInt(sc.nextLine()); 
            System.out.print("Salary: "); 
            double salary = Double.parseDouble(sc.nextLine()); 
            System.out.print("Address: "); 
            String address = sc.nextLine(); 
 
            employeeList[i] = new Employee(name, id, salary, address); 
        } 
 
        int choice = 0; 
        do { 
             
            System.out.println("\nEmployee Management System"); 
            System.out.println("1. Insert Employee"); 
            System.out.println("2. Display Employees"); 
            System.out.println("3. Search Employee"); 
            System.out.println("4. Delete Employee"); 
            System.out.println("0. Exit"); 
 
            System.out.print("\nEnter your choice: "); 
            choice = Integer.parseInt(sc.nextLine()); 
 
            switch (choice) { 
                case 1: 
                    System.out.println("Enter the details of the new employee:"); 
                    System.out.print("Name: "); 
                    String name = sc.nextLine(); 
                    System.out.print("ID: "); 
                    int id = Integer.parseInt(sc.nextLine()); 
                    System.out.print("Salary: "); 
                    double salary = Double.parseDouble(sc.nextLine()); 
                    System.out.print("Address: "); 
                    String address = sc.nextLine(); 
 
                     
                    Employee newEmployee = new Employee(name, id, salary, address); 
                     
                    Employee[] temp = new Employee[employeeList.length + 1]; 
                    System.arraycopy(employeeList, 0, temp, 0, employeeList.length); 
                    temp[temp.length - 1] = newEmployee; 
                    employeeList = temp; 
 
                    System.out.println("Employee added successfully!"); 
                    break; 
 
                case 2: 
                    System.out.println("\nEmployee List:"); 
                    System.out.println("Manager information:"); 
                    manager.display(); 
                    System.out.println("Employee information:"); 
                    for (Employee e : employeeList) { 
                        e.display(); 
                    } 
                    break; 
 
                case 3: 
                    System.out.print("Enter the name / id / address for search: "); 
                    String searchItem = sc.nextLine(); 
                    boolean employeeFound = false; 
 
                    for (Employee e : employeeList) { 
                        if (e.getName().equalsIgnoreCase(searchItem) || e.getId() == Integer.parseInt(searchItem) 
                                || e.getAddress().equalsIgnoreCase(searchItem)) { 
                            System.out.println("Employee found:"); 
                            e.display(); 
                            employeeFound = true; 
                        } 
                    } 
 
                    if (!employeeFound) { 
                        System.out.println("Employee not found."); 
                    } 
                    break; 
 
                case 4: 
                    System.out.print("Enter the name / id for delete: "); 
                    String deleteItem = sc.nextLine(); 
                    boolean employeeDeleted = false; 
 
                    for (int i = 0; i < employeeList.length; i++) { 
                        if (employeeList[i].getName().equalsIgnoreCase(deleteItem) 
                                || employeeList[i].getId() == Integer.parseInt(deleteItem)) { 
                             
                            System.arraycopy(employeeList, i + 1, employeeList, i, employeeList.length - i - 1); 
                            Employee[] tempArray = new Employee[employeeList.length - 1]; 
                            System.arraycopy(employeeList, 0, tempArray, 0, tempArray.length); 
                            employeeList = tempArray; 
                            employeeDeleted = true; 
                            System.out.println("Employee deleted successfully."); 
                            break; 
                        } 
                    } 
 
                    if (!employeeDeleted) { 
                        System.out.println("Employee not found."); 
                    } 
                    break; 
 
                case 0: 
                    System.out.println("Exiting..."); 
                    break; 
 
                default: 
                    System.out.println("Invalid choice. Please enter a valid option."); 
                    break; 
            } 
        } while (choice != 0); 
 
        sc.close(); 
    } 
 
     
}
