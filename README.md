# javaproblem-solving-by-for-loop
Count how many digits are in a given number.
class Main {
    public static void main(String[] args) {
        int num=12345;
        System.out.println("To count the numbers of give number");
        int count=0;
        for(int i=1;num>0;i++){
            num=num/10;
            count++;
        }
        System.out.println(count);
    }
}
