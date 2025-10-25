import java.sql.*;
import java.util.Scanner;

public class ProductCRUD {

    private static final String URL = "jdbc:mysql://localhost:3306/shopdb?useSSL=false&serverTimezone=UTC";
    private static final String USER = "root";
    private static final String PASS = "yourpassword";

    private static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }

    private static void insertProduct(Scanner sc) {
        System.out.println("Enter name:");
        String name = sc.nextLine();
        System.out.println("Enter price:");
        double price = Double.parseDouble(sc.nextLine());
        System.out.println("Enter quantity:");
        int qty = Integer.parseInt(sc.nextLine());

        String sql = "INSERT INTO Product(name, price, quantity) VALUES (?, ?, ?)";
        try (Connection conn = getConnection();
             PreparedStatement pst = conn.prepareStatement(sql)) {
            pst.setString(1, name);
            pst.setDouble(2, price);
            pst.setInt(3, qty);
            int rows = pst.executeUpdate();
            System.out.println(rows + " product(s) inserted.");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    private static void listProducts() {
        String sql = "SELECT * FROM Product";
        try (Connection conn = getConnection();
             Statement st = conn.createStatement();
             ResultSet rs = st.executeQuery(sql)) {
            System.out.println("ID | Name | Price | Quantity");
            while (rs.next()) {
                System.out.printf("%d | %s | %.2f | %d%n",
                        rs.getInt("id"),
                        rs.getString("name"),
                        rs.getDouble("price"),
                        rs.getInt("quantity"));
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    private static void updateProduct(Scanner sc) {
        System.out.println("Enter product ID to update:");
        int id = Integer.parseInt(sc.nextLine());
        System.out.println("Enter new name:");
        String name = sc.nextLine();
        System.out.println("Enter new price:");
        double price = Double.parseDouble(sc.nextLine());
        System.out.println("Enter new quantity:");
        int qty = Integer.parseInt(sc.nextLine());

        String sql = "UPDATE Product SET name = ?, price = ?, quantity = ? WHERE id = ?";
        try (Connection conn = getConnection();
             PreparedStatement pst = conn.prepareStatement(sql)) {
            pst.setString(1, name);
            pst.setDouble(2, price);
            pst.setInt(3, qty);
            pst.setInt(4, id);
            int rows = pst.executeUpdate();
            System.out.println(rows + " product(s) updated.");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    private static void deleteProduct(Scanner sc) {
        System.out.println("Enter product ID to delete:");
        int id = Integer.parseInt(sc.nextLine());

        String sql = "DELETE FROM Product WHERE id = ?";
        try (Connection conn = getConnection();
             PreparedStatement pst = conn.prepareStatement(sql)) {
            pst.setInt(1, id);
            int rows = pst.executeUpdate();
            System.out.println(rows + " product(s) deleted.");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        while (true) {
            System.out.println("\n*** Product CRUD Menu ***");
            System.out.println("1. Add Product");
            System.out.println("2. List Products");
            System.out.println("3. Update Product");
            System.out.println("4. Delete Product");
            System.out.println("5. Exit");
            System.out.print("Enter choice: ");
            String choice = sc.nextLine();

            switch (choice) {
                case "1":
                    insertProduct(sc);
                    break;
                case "2":
                    listProducts();
                    break;
                case "3":
                    updateProduct(sc);
                    break;
                case "4":
                    deleteProduct(sc);
                    break;
                case "5":
                    System.out.println("Exiting…");
                    sc.close();
                    return;
                default:
                    System.out.println("Invalid choice. Try again.");
            }
        }
    }
}
