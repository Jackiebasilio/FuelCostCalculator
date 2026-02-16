# FuelCostCalculator
This program calculates the fuel cost per 100 miles and how far your car can travel with a full tank of gas. It was created as my first assignment for CSC262 Programming in Java
package myClass;

import java.util.Scanner;
import java.text.DecimalFormat;

public class FuelCostCalculator {
	
	public static void main(String[] args) {
		// Display match what the program does
		System.out.println("This program calculates the fuel cost per 100 miles");
		System.out.println("and how far your car can travel with a full tank of gas.\n");
	
		Scanner input= new Scanner(System.in);
		
		// --- INPUT: Gallons in tank ---
		 System.out.print("Enter the number of gallons of gas in the tank (floating point number):");
		 double gallonsInTank = input.nextDouble (); 
		 
		 //Validate gallonsInTank input
		 while (gallonsInTank < 0) {
			 System.out.print("Invalid input. Gallons cannot be negative. Please enter again: ");
			 gallonsInTank = input.nextDouble();
		 }
		 //--- INPUT: Miles per gallon ---
		 System.out.print("Enter the fuel eficiency in miles per gallon (floating point number): ");
		 double milesPerGallon = input.nextDouble(); 
		 
		 // Validate milesPerGallon input
		 while (milesPerGallon <= 0) {
			 System.out.print("Invalid inout. MPG must be greater than 0. Please enter again: ");
			 milesPerGallon = input.nextDouble();
		 }
		 
		 // -- INPUT: Price per gallon ---
		 System.out.print("Enter the price of gas per gallon (floating point number): ");
		 double pricePerGallon = input.nextDouble();
		 
		 // Validate price PerGallon input
		 while (pricePerGallon < 0) {
			 System.out.print("Invalid input. Price cannot be negative. Please enter again: ");
			 pricePerGallon = input.nextDouble();
		 }
		 
		 // --- Calculations ---
		 double gallonsPer100Miles = 100.0 / milesPerGallon;
		 double costPer100Miles = gallonsPer100Miles * pricePerGallon;
		 int distanceWithFullTank = (int) (gallonsInTank * milesPerGallon);
		 
		 //Format for monetary values
		 DecimalFormat moneyFormat = new DecimalFormat ("$0.00");
		 
		 //DIsplay results
		 System.out.println("\n----- Results -----");
		 System.out.println("Cost per 100 miles: " + moneyFormat.format(costPer100Miles));
		 System.out.println("Distance the car can travel with a full tank: " + distanceWithFullTank + "miles");
		 
		 // Close the scanner
		 input.close();
	}
