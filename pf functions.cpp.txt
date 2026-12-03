

#include <iostream>
using namespace std;
//welcome message
void display()
{
	cout << "welcome to ESHAL MUZNA travellers";
}
//user will be shown the destination menu
int Destination()
{
	int destination;
	cout << " choose between 1-4 " << endl;
	cout << "1.Murree Transport = Rs 4000/person" << endl;
	cout << "2.Hunza Transport = Rs 15000/person" << endl;
	cout << "3.Swat Transport = Rs 6000/person" << endl;
	cout << "4.Naran Transport = Rs 8000.person" << endl;
	cin >> destination;
	return destination;
}
//activities menu will be shown and user will select from it
int activities()
{
	int ACTIVITIES;
	cout << "choose (1-5)" << endl;
	cout << "1.sight seeing Rs 600/person" << endl;
	cout << "2.hiking Rs 1200/person" << endl;
	cout << "3. boating Rs 1100/person" << endl;
	cout << "4.Museum Rs 350/person" << endl;
	cout << "5.adventure Rs 1800/person" << endl;
	cout << "press 0 for no activities or if you donot want to see the menu again" << endl;
	cin >> ACTIVITIES;
	return ACTIVITIES;
}
//accomodation cost will be calculated at this satge
int accomodation(int stay, int destination, int people)
{
	int accomodationFee;
	if (stay == 1)
		accomodationFee = 0;
	else if (destination == 1)
		accomodationFee = (9000 / 2) * people * (stay - 1);
	else if (destination == 2)
		accomodationFee = (18000 / 2) * people * (stay - 1);
	else if (destination == 3)
		accomodationFee = (8000 / 2) * people * (stay - 1);
	else if (destination == 4)
		accomodationFee = (10000 / 2) * people * (stay - 1);
	return accomodationFee;
}
//food menu will be shown to the user
int food()
{
	int meal;
	cout << "please select between 1 to 4";
	cout << "select the food of the destination you are going to" << endl;
	cout << "1.food in murree = 3000 per head" << endl;
	cout << "2.food in hunza = 3000 per head" << endl;
	cout << "3.food in swat = 2000 per head" << endl;
	cout << "4.food in naran = 2500 per head" << endl;
	cin >> meal;
	return meal;
}

//user will enter the number of travellers and it will keep on
//asking the user the number of travellers if the user will enter travellers in 
//negative numbers

int travellers()
{
	int people;
	cout << "enter no of travellers";
	cin >> people;
	while (people <= 0)
	{
		cout << "enter correct no of travellers";
		cin >> people;

	}
	return people;
}
int main()
{
	int budget, place, TRAVELLERS, transportation, stay, activityChoice, accomodationBill, cuisine, foodBill;
	int Bill = 0;
	int activityBill = 0;
	cout << "enter your budget";
	cin >> budget;
	//while loop will validate that the budget should not be 0 or less 
	//than 0
	while (budget <= 0)
	{
		cout << "enter budget again";
		cin >> budget;
	}
	//we have used do while loop because 
	// we want to show user the menu atleast once
	//it will keep on showing if the user enters incorrect 
	//values

	do
	{
		place = Destination();
		if (place < 1 || place > 4)
			cout << "wrong destination entered try again";
	} while (place < 1 || place >4);

	TRAVELLERS = travellers();

	if (place == 1)
	{
		transportation = 4000 * TRAVELLERS;

	}
	else if (place == 2)
	{
		transportation = 15000 * TRAVELLERS;

	}
	else if (place == 3)
	{
		transportation = 6000 * TRAVELLERS;

	}
	else if (place == 4)
	{
		transportation = 8000 * TRAVELLERS;

	}
	// final transportation cost of the place 
	// user selects will be added in the bill

	Bill = Bill + transportation;
	//again we have used do while loop to show the 
	//activities menu atleast once
	do
	{
		activityChoice = activities();
		if (activityChoice == 1)
			activityBill = activityBill + 600 * TRAVELLERS;
		else if (activityChoice == 2)
			activityBill = activityBill + 1200 * TRAVELLERS;
		else if (activityChoice == 3)
			activityBill = activityBill + 1100 * TRAVELLERS;
		else if (activityChoice == 4)
			activityBill = 350 * TRAVELLERS;
		else if (activityChoice == 5)
			activityBill = activityBill + 1800 * TRAVELLERS;
		else if (activityChoice == 0)
			activityBill = activityBill + 0;
		else if (activityChoice != 0)
			cout << "An invalid value given";

		Bill = activityBill + Bill;
	} while (activityChoice !=0);

	cout << "enter the days you want to stay";
	cin >> stay;
	while (stay <= 0)
	{
		cout << " enter correct no of days";
		cin >> stay;
	}
	accomodation(stay, place, TRAVELLERS);
    accomodationBill = accomodation(stay, place, TRAVELLERS);
	Bill = Bill + accomodationBill;
	//again a do while loop is being used so that it will 
	// validate the input and alsoshow the menu atleast once
	do
	{
		cuisine = food();
	} while (cuisine < 1 || cuisine>4);

	if (cuisine == 1)
	{
		foodBill = 3000 * TRAVELLERS * stay;
	}
    else if (cuisine == 2)
	{
        foodBill = 3000 * TRAVELLERS * stay;	
	}
	else if (cuisine == 3)
	{
		foodBill = 2000 * TRAVELLERS * stay;
	}
	else if (cuisine == 4)
	{
		foodBill = 2500 * TRAVELLERS * stay;
	}
	//food bill will be added in the total bill
	Bill = Bill + foodBill;
	cout << "your total Bill is" << Bill;
	cout << "accomodation =" << accomodationBill << endl;
	cout << "transportation =" << transportation << endl;
	cout << "food bill ="<< foodBill << endl;
	cout << "activity cost" << activityBill << endl;
	// these if and else if statements will show the exceeding
	//and remaing money 
	if (Bill > budget)
	{
		cout << "OVER BUDGET" << endl;
		cout << "exceeded by PKR" <<( Bill-budget ) << endl;
	}
	else if (budget >= Bill)
	{
		cout << "WITHIN BUDGET" << endl;
		cout << "remaining PKR" << (budget - Bill);
	}
	return 0;

}