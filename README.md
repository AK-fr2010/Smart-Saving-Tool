# Smart-Saving-Tool

    import java.util.Scanner;
     public class Main {
      public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double targetAmount ;
        double currentAmount = 0 ;
        double productAmount ;

        System.out.println("Welcome to program which will help you save your money from useless junk .");
        System.out.print("Please Enter Your Name :");
        String name = scanner.nextLine();

        System.out.println("Hi" + name + " !");
        System.out.print("Please Enter Your Target Amount :");
        targetAmount = scanner.nextDouble();
        double close = targetAmount / 2 ;
        double extremelyClose =  targetAmount / 1.25 ;


        do {
            System.out.print("Please Enter The Amount of the Product you wish to buy:");
            productAmount = scanner.nextDouble();
            currentAmount += productAmount;
            if(currentAmount >= close) {
                System.out.printf("Reaching close to the limit 😊 (i.e bigger than %.1f)\n" , close);
            }
            else if(currentAmount >= extremelyClose) {
                System.out.printf("Reaching extremely close to the limit ♨️ (i.e bigger than  %.1f)\n",extremelyClose );
            }
        }while(targetAmount > currentAmount);

        System.out.printf("You have reached the limit of %.1f\n" , targetAmount);

        System.out.println("Thank you for using this program.");

        System.out.println("-------------------------------------");



        scanner.close();
    }
}
