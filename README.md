public class Task2_Primitive {

    public static void main(String[] args) {

        // Integer data types
        byte b = 10;        
        short s = 100;        
        int i = 1000;         
        long l = 100000L;     

        // Floating data types
        float f = 10.5f;      
        double d = 99.99;     

        // Character data type
        char c = 'A';        

        // Boolean data type
        boolean flag = true; 

        System.out.println("byte value: " + b+" => byte:"+Byte.BYTES );//1byte
        System.out.println("short value: " + s+" => byte:"+Short.BYTES);//2byte
        System.out.println("int value: " + i+" => byte:"+Integer.BYTES);//4byte
        System.out.println("long value: " + l+" => byte:"+Long.BYTES);//8byte
        System.out.println("float value: " + f+" => byte:"+Float.BYTES);//4byte
        System.out.println("double value: " + d+" => byte:"+Double.BYTES);//8byte
        System.out.println("char value: " + c+" => byte:"+Character.BYTES);//2byte
        System.out.println("boolean value: " + flag);//1byte
