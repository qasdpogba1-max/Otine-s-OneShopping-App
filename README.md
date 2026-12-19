import java.awt.BorderLayout;
import java.awt.CardLayout;
import java.awt.Dimension;
import java.awt.FlowLayout;
import java.awt.Font;
import java.awt.GridLayout;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import javax.swing.BorderFactory;
import javax.swing.JButton;
import javax.swing.JComboBox;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JPanel;
import javax.swing.JPasswordField;
import javax.swing.JScrollPane;
import javax.swing.JTextArea;
import javax.swing.JTextField;
import javax.swing.SwingConstants;
import javax.swing.SwingUtilities;

public class Main {
    private final List<Product> products = new ArrayList<>();
    private final Map<String, Integer> cart = new LinkedHashMap<>();
    private final Map<String, String> users = new LinkedHashMap<>();
    private final Map<String, String[]> userDetails = new LinkedHashMap<>();
    private final JFrame frame = new JFrame("Otine's OneShopping App");
    private JTextArea cartDetails;
    private JLabel cartTotal;
    private String username;

    private Main() {
        products.add(new Product("p1", "Wireless Noise-Canceling Headphones", 8500, 14, "Electronics"));
        products.add(new Product("p2", "Mechanical Gaming Keyboard", 6200, 9, "Electronics"));
        products.add(new Product("p3", "Handwoven Sisal Basket Set", 2400, 20, "Home & Living"));
        products.add(new Product("p4", "Single-Origin AA Roasted Coffee (1kg)", 1800, 35, "Groceries"));
        products.add(new Product("p5", "Portable Bluetooth Speaker", 3900, 18, "Electronics"));
        products.add(new Product("p6", "Cotton Throw Blanket", 3200, 12, "Home & Living"));

        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setMinimumSize(new Dimension(720, 520));
        frame.setSize(900, 650);
        frame.setLocationRelativeTo(null);
        showAccountPane();
        frame.setVisible(true);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(Main::new);
    }

    private void showAccountPane() {
        JPanel page = new JPanel(new BorderLayout(12, 12));
        page.setBorder(BorderFactory.createEmptyBorder(30, 40, 30, 40));

        JLabel title = new JLabel("Otine's OneShopping App", SwingConstants.CENTER);
        title.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 26));
        JLabel subtitle = new JLabel("Offline shop — sign in or create an account", SwingConstants.CENTER);
        JPanel heading = new JPanel(new GridLayout(2, 1, 4, 4));
        heading.add(title);
        heading.add(subtitle);
        page.add(heading, BorderLayout.NORTH);

        CardLayout cardLayout = new CardLayout();
        JPanel accountCards = new JPanel(cardLayout);

        JTextField loginNameField = new JTextField(20);
        JPasswordField loginPasswordField = new JPasswordField(20);
        JButton loginButton = new JButton("Log in");
        JButton openRegistrationButton = new JButton("Register");
        JPanel loginForm = new JPanel(new GridLayout(2, 2, 10, 12));
        loginForm.add(new JLabel("Username"));
        loginForm.add(loginNameField);
        loginForm.add(new JLabel("Password"));
        loginForm.add(loginPasswordField);
        JPanel loginButtons = new JPanel(new FlowLayout(FlowLayout.CENTER, 12, 8));
        loginButtons.add(loginButton);
        loginButtons.add(openRegistrationButton);
        JPanel loginPane = new JPanel(new BorderLayout(8, 12));
        loginPane.add(loginForm, BorderLayout.CENTER);
        loginPane.add(loginButtons, BorderLayout.SOUTH);
        accountCards.add(loginPane, "login");

        JTextField registerNameField = new JTextField(20);
        JTextField firstNameField = new JTextField(20);
        JTextField secondNameField = new JTextField(20);
        JTextField emailField = new JTextField(20);
        JPasswordField registerPasswordField = new JPasswordField(20);
        JPasswordField confirmPasswordField = new JPasswordField(20);
        JPanel registrationForm = new JPanel(new GridLayout(6, 2, 10, 8));
        registrationForm.add(new JLabel("Username"));
        registrationForm.add(registerNameField);
        registrationForm.add(new JLabel("First name"));
        registrationForm.add(firstNameField);
        registrationForm.add(new JLabel("Second name"));
        registrationForm.add(secondNameField);
        registrationForm.add(new JLabel("Email address"));
        registrationForm.add(emailField);
        registrationForm.add(new JLabel("Password"));
        registrationForm.add(registerPasswordField);
        registrationForm.add(new JLabel("Confirm password"));
        registrationForm.add(confirmPasswordField);
        registrationForm.setBorder(BorderFactory.createTitledBorder("Registration details"));
        JButton createAccountButton = new JButton("Register");
        JButton backToLoginButton = new JButton("Back to log in");
        JPanel registrationButtons = new JPanel(new FlowLayout(FlowLayout.CENTER, 12, 8));
        registrationButtons.add(createAccountButton);
        registrationButtons.add(backToLoginButton);
        JPanel registrationPane = new JPanel(new BorderLayout(8, 12));
        registrationPane.add(registrationForm, BorderLayout.CENTER);
        registrationPane.add(registrationButtons, BorderLayout.SOUTH);
        accountCards.add(registrationPane, "register");

        JPanel accountBox = new JPanel(new BorderLayout(8, 16));
        accountBox.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createTitledBorder("Customer account"),
                BorderFactory.createEmptyBorder(20, 24, 20, 24)));
        accountBox.add(accountCards, BorderLayout.CENTER);
        page.add(accountBox, BorderLayout.CENTER);

        JLabel note = new JLabel("Accounts and orders are stored only for this app session.", SwingConstants.CENTER);
        page.add(note, BorderLayout.SOUTH);

        loginButton.addActionListener(event -> {
            String name = loginNameField.getText().trim();
            String password = new String(loginPasswordField.getPassword());
            String savedPassword = users.get(name.toLowerCase(Locale.ROOT));
            if (savedPassword != null && savedPassword.equals(password)) {
                username = name;
                showShop();
            } else {
                JOptionPane.showMessageDialog(frame,
                        "Account not found or password is incorrect. Register first if you are new.",
                        "Could not log in", JOptionPane.WARNING_MESSAGE);
            }
        });

        openRegistrationButton.addActionListener(event -> cardLayout.show(accountCards, "register"));
        backToLoginButton.addActionListener(event -> cardLayout.show(accountCards, "login"));
        createAccountButton.addActionListener(event -> {
            String name = registerNameField.getText().trim();
            String firstName = firstNameField.getText().trim();
            String secondName = secondNameField.getText().trim();
            String email = emailField.getText().trim();
            String password = new String(registerPasswordField.getPassword());
            String confirmPassword = new String(confirmPasswordField.getPassword());
            if (name.length() < 2 || password.length() < 4 || firstName.isEmpty()
                    || secondName.isEmpty() || !email.matches("^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$")) {
                JOptionPane.showMessageDialog(frame,
                        "Enter first and second names, a valid email address, a username of at least 2 characters, and a password of at least 4 characters.",
                        "Registration details needed", JOptionPane.WARNING_MESSAGE);
                return;
            }
            if (!password.equals(confirmPassword)) {
                JOptionPane.showMessageDialog(frame, "The passwords do not match.",
                        "Check password", JOptionPane.WARNING_MESSAGE);
                return;
            }
            String key = name.toLowerCase(Locale.ROOT);
            if (users.containsKey(key)) {
                JOptionPane.showMessageDialog(frame, "That account already exists. Please log in.",
                        "Account exists", JOptionPane.INFORMATION_MESSAGE);
                return;
            }
            users.put(key, password);
            userDetails.put(key, new String[]{firstName, secondName, email});
            username = name;
            showShop();
        });

        frame.setContentPane(page);
        frame.revalidate();
        frame.repaint();
    }

    private void showShop() {
        JPanel page = new JPanel(new BorderLayout(12, 12));
        page.setBorder(BorderFactory.createEmptyBorder(14, 18, 14, 18));

        JLabel heading = new JLabel("Welcome, " + username + " — Shop Otine", SwingConstants.CENTER);
        heading.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 22));
        page.add(heading, BorderLayout.NORTH);

        JPanel productList = new JPanel(new GridLayout(0, 1, 6, 6));
        for (Product product : products) {
            JPanel row = new JPanel(new BorderLayout(10, 4));
            row.setBorder(BorderFactory.createCompoundBorder(
                    BorderFactory.createEtchedBorder(), BorderFactory.createEmptyBorder(8, 10, 8, 10)));
            JLabel details = new JLabel("<html><b>" + product.name + "</b><br>" + product.category
                    + " | KSh " + String.format("%,d", product.price) + " | " + product.stock + " in stock</html>");
            JButton addButton = new JButton("Add to cart");
            addButton.addActionListener(event -> addToCart(product));
            row.add(details, BorderLayout.CENTER);
            row.add(addButton, BorderLayout.EAST);
            productList.add(row);
        }
        page.add(new JScrollPane(productList), BorderLayout.CENTER);

        JPanel cartPanel = new JPanel(new BorderLayout(8, 8));
        cartPanel.setPreferredSize(new Dimension(285, 100));
        cartPanel.setBorder(BorderFactory.createTitledBorder("Your cart"));
        cartDetails = new JTextArea(12, 22);
        cartDetails.setEditable(false);
        cartDetails.setLineWrap(true);
        cartDetails.setWrapStyleWord(true);
        cartTotal = new JLabel("Total: KSh 0");
        JComboBox<String> paymentMethod = new JComboBox<>(new String[]{"M-Pesa", "Bank transfer"});
        JButton checkoutButton = new JButton("Place order");
        checkoutButton.addActionListener(event -> checkout((String) paymentMethod.getSelectedItem()));
        JPanel payment = new JPanel(new GridLayout(3, 1, 4, 4));
        payment.add(paymentMethod);
        payment.add(checkoutButton);
        payment.add(new JLabel("Demo only: no payment is processed."));
        cartPanel.add(new JScrollPane(cartDetails), BorderLayout.CENTER);
        JPanel cartFooter = new JPanel(new BorderLayout(4, 4));
        cartFooter.add(cartTotal, BorderLayout.NORTH);
        cartFooter.add(payment, BorderLayout.CENTER);
        cartPanel.add(cartFooter, BorderLayout.SOUTH);
        page.add(cartPanel, BorderLayout.EAST);

        frame.setContentPane(page);
        frame.revalidate();
        frame.repaint();
        refreshCart();
    }

    private void addToCart(Product product) {
        int quantity = cart.containsKey(product.id) ? cart.get(product.id) : 0;
        if (quantity >= product.stock) {
            JOptionPane.showMessageDialog(frame, "No more stock is available for " + product.name + ".");
            return;
        }
        cart.put(product.id, quantity + 1);
        refreshCart();
    }

    private void refreshCart() {
        if (cartDetails == null) {
            return;
        }
        StringBuilder contents = new StringBuilder();
        long total = 0;
        for (Map.Entry<String, Integer> item : cart.entrySet()) {
            Product product = findProduct(item.getKey());
            long lineTotal = product.price * item.getValue();
            total += lineTotal;
            contents.append(product.name).append(" x ").append(item.getValue())
                    .append(" — KSh ").append(String.format("%,d", lineTotal)).append("\n\n");
        }
        cartDetails.setText(contents.length() == 0 ? "Your cart is empty." : contents.toString());
        cartTotal.setText("Total: KSh " + String.format("%,d", total));
    }

    private void checkout(String payment) {
        if (cart.isEmpty()) {
            JOptionPane.showMessageDialog(frame, "Add an item to your cart first.");
            return;
        }
        long total = 0;
        for (Map.Entry<String, Integer> item : cart.entrySet()) {
            Product product = findProduct(item.getKey());
            if (product == null || product.stock < item.getValue()) {
                JOptionPane.showMessageDialog(frame, "An item is unavailable or out of stock.");
                return;
            }
            total += product.price * item.getValue();
        }
        for (Map.Entry<String, Integer> item : cart.entrySet()) {
            findProduct(item.getKey()).stock -= item.getValue();
        }
        cart.clear();
        refreshCart();
        JOptionPane.showMessageDialog(frame,
                "Order recorded for " + username + ": KSh " + String.format("%,d", total)
                        + " via " + payment + ".\nOffline demo: no money was transferred.",
                "Order placed", JOptionPane.INFORMATION_MESSAGE);
    }

    private Product findProduct(String id) {
        for (Product product : products) {
            if (product.id.equals(id)) {
                return product;
            }
        }
        return null;
    }

    private static final class Product {
        private final String id;
        private final String name;
        private final long price;
        private int stock;
        private final String category;

        private Product(String id, String name, long price, int stock, String category) {
            this.id = id;
            this.name = name;
            this.price = price;
            this.stock = stock;
            this.category = category;
        }
    }
}
