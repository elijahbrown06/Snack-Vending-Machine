# Snack-Vending-Machine

import java.util.ArrayList;
import java.util.Scanner;

// Snack class
class SnackVendingMachine {

    // Private variables
    private String name;
    private int priceInCents;
    private int quantity;

    // Constructor
    public SnackVendingMachine(String name, int priceInCents, int quantity) {
        this.name = name;
        this.priceInCents = priceInCents;
        this.quantity = quantity;
    }

    // Return snack name
    public String getName() {
        return name;
    }

    // Return snack price
    public int getPriceInCents() {
        return priceInCents;
    }

    // Return snack quantity
    public int getQuantity() {
        return quantity;
    }

    // Check if snack is available
    public boolean isAvailable() {
        return quantity > 0;
    }

    // Sell one snack
    public boolean sellOne() {

        if (quantity > 0) {
            quantity--;
            return true;
        }

        return false;
    }

    // Add snacks to inventory
    public void restock(int amount) {

        if (amount > 0) {
            quantity += amount;
        }
    }
}

// VendingMachine class
class VendingMachine {

    // ArrayList to store snacks
    private ArrayList<SnackVendingMachine> snacks;

    // Constructor
    public VendingMachine() {

        snacks = new ArrayList<SnackVendingMachine>();

        snacks.add(new SnackVendingMachine("Skittles", 150, 10));
        snacks.add(new SnackVendingMachine("KitKat", 150, 10));
        snacks.add(new SnackVendingMachine("Snickers", 150, 10));
        snacks.add(new SnackVendingMachine("Gushers", 150, 10));
        snacks.add(new SnackVendingMachine("Sour Patch Kids", 150, 10));
    }

    // Display snack menu
    public void displayMenu() {

        System.out.println("\n=================================");
        System.out.println("       SNACK VENDING MACHINE");
        System.out.println("=================================");

        for (int i = 0; i < snacks.size(); i++) {

            SnackVendingMachine snack = snacks.get(i);

            System.out.println((i + 1) + ". "
                    + snack.getName()
                    + " - $"
                    + formatMoney(snack.getPriceInCents())
                    + " | Quantity: "
                    + snack.getQuantity());
        }

        System.out.println("6. Exit");
        System.out.println("=================================");
    }

    // Get snack based on customer selection
    public SnackVendingMachine getSnack(int choice) {

        if (choice >= 1 && choice <= snacks.size()) {
            return snacks.get(choice - 1);
        }

        return null;
    }

    // Display current inventory
    public void displayInventory() {

        System.out.println("\n========== INVENTORY ==========");

        for (SnackVendingMachine snack : snacks) {

            System.out.println(snack.getName()
                    + ": "
                    + snack.getQuantity()
                    + " remaining");
        }

        System.out.println("================================");
    }

    // Format cents into dollars
    public String formatMoney(int cents) {

        return String.format("%.2f", cents / 100.0);
    }
}

// Main class
public class Main {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        // Create vending machine
        VendingMachine machine = new VendingMachine();

        boolean running = true;

        System.out.println("Welcome to the Snack Vending Machine!");

        // Main program loop
        while (running) {

            // Display menu
            machine.displayMenu();

            System.out.print("Select a snack (1-5) or 6 to exit: ");

            int choice = readInt(input);

            // Exit program
            if (choice == 6) {

                System.out.println("\nThank you for visiting!");
                running = false;
            }

            // Process snack selection
            else {

                SnackVendingMachine selectedSnack = machine.getSnack(choice);

                // Check for invalid selection
                if (selectedSnack == null) {

                    System.out.println("Invalid selection. Try again.");
                }

                // Check inventory
                else if (!selectedSnack.isAvailable()) {

                    System.out.println("Sorry, this snack is sold out.");
                }

                else {

                    System.out.println("\nYou selected: "
                            + selectedSnack.getName());

                    System.out.println("Price: $"
                            + machine.formatMoney(
                            selectedSnack.getPriceInCents()));

                    int balance = 0;
                    boolean cancelled = false;

                    // Payment loop
                    while (balance < selectedSnack.getPriceInCents()
                            && !cancelled) {

                        System.out.println("\nCurrent balance: $"
                                + machine.formatMoney(balance));

                        System.out.println("\nInsert money:");
                        System.out.println("1. Nickel ($0.05)");
                        System.out.println("2. Dime ($0.10)");
                        System.out.println("3. Quarter ($0.25)");
                        System.out.println("4. Dollar ($1.00)");
                        System.out.println("5. Cancel purchase");

                        System.out.print("Your choice: ");

                        int moneyChoice = readInt(input);

                        // Process payment
                        switch (moneyChoice) {

                            case 1:
                                balance += 5;
                                System.out.println("Nickel accepted.");
                                break;

                            case 2:
                                balance += 10;
                                System.out.println("Dime accepted.");
                                break;

                            case 3:
                                balance += 25;
                                System.out.println("Quarter accepted.");
                                break;

                            case 4:
                                balance += 100;
                                System.out.println("Dollar accepted.");
                                break;

                            case 5:
                                System.out.println("\nPurchase cancelled.");

                                System.out.println("Refund: $"
                                        + machine.formatMoney(balance));

                                cancelled = true;
                                break;

                            default:
                                System.out.println(
                                        "Invalid money selection.");
                        }
                    }

                    // Complete purchase if not cancelled
                    if (!cancelled) {

                        int change = balance
                                - selectedSnack.getPriceInCents();

                        // Update inventory
                        if (selectedSnack.sellOne()) {

                            System.out.println("\nPurchase successful!");

                            System.out.println("Dispensing "
                                    + selectedSnack.getName() + "...");

                            System.out.println("Change returned: $"
                                    + machine.formatMoney(change));

                            System.out.println("Enjoy your snack!");

                            // Show updated inventory
                            machine.displayInventory();
                        }
                    }
                }
            }
        }

        input.close();
    }

    // Read and validate integer input
    public static int readInt(Scanner input) {

        try {

            return Integer.parseInt(input.nextLine());

        } catch (NumberFormatException e) {

            System.out.println("Please enter a valid number.");

            return -1;
        }
    }
}

