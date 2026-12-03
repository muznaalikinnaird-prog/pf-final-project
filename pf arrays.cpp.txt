#include <iostream>
#include <string>
using namespace std;

// only the array sizes are global
const int DESTINATIONS = 4;
const int ACTIVITIES = 5;

// welcome message
void display()
{
    cout << "Welcome to ESHAL MUZNA Travellers" << endl;
}

// shows all destinations with their three rates
void viewDestinations(const string names[], const int stayRate[],
    const int travelRate[], const int mealRate[], int size)
{
    for (int i = 0; i < size; i++)
    {
        cout << i + 1 << ". " << names[i]
            << "Accommodation (per room per night): Rs " << stayRate[i]
            << "Transport(per person) : Rs " << travelRate[i]
            << "Food (per person per day): Rs " << mealRate[i] << endl;
    }
}

// asks for a destination until a valid number is entered
int Destination(const string names[], const int stayRate[],
    const int travelRate[], const int mealRate[], int size)
{
    int destination;
    do
    {
        viewDestinations(names, stayRate, travelRate, mealRate, size);
        cout << "Choose destination (1-" << size << "): ";
        cin >> destination;
        if (destination < 1 || destination > size)
            cout << "Wrong destination entered, try again" << endl;
    } while (destination < 1 || destination > size);
    return destination - 1; // array index
}

// asks for number of travellers
int travellers()
{
    int people;
    cout << "Enter number of travellers: ";
    cin >> people;
    return people;
}

// user selects activities; returns total activity cost
int activities(const string names[], const int cost[][ACTIVITIES],
    bool selected[], int destination, int people)
{
    // clear selections from any earlier trip
    for (int j = 0; j < ACTIVITIES; j++)
        selected[j] = false;

    int choice;
    do
    {
        cout << "\nActivities (price per person):" << endl;
        for (int j = 0; j < ACTIVITIES; j++)
            cout << j + 1 << ". " << names[j] << " Rs " << cost[destination][j] << endl;
        cout << "0. Finish / no more activities" << endl;
        cin >> choice;

        if (choice < 0 || choice > ACTIVITIES)
            cout << "An invalid value given" << endl;
        else if (choice != 0)
            selected[choice - 1] = true;
    } while (choice != 0);

    int sum = 0;
    for (int j = 0; j < ACTIVITIES; j++)
        if (selected[j])
            sum += cost[destination][j];
    return sum * people;
}

// accommodation: rooms (2 per room, rounded up) x nights x rate
int accomodation(int stay, int destination, int people, const int stayRate[])
{
    int rooms = (people + 1) / 2;
    int nights = stay - 1;
    return stayRate[destination] * rooms * nights;
}

// food: rate x travellers x days
int food(int stay, int destination, int people, const int mealRate[])
{
    return mealRate[destination] * people * stay;
}

// runs the whole trip planning steps
void planTrip(const string destNames[], const int stayRate[],
    const int travelRate[], const int mealRate[],
    const string actNames[], const int cost[][ACTIVITIES],
    bool selected[])
{
    int budget, stay;

    cout << "Enter your budget: ";
    cin >> budget;
    while (budget <= 0)
    {
        cout << "Enter budget again: ";
        cin >> budget;
    }

    int place = Destination(destNames, stayRate, travelRate, mealRate, DESTINATIONS);
    int people = travellers();
    int transportation = travelRate[place] * people;
    int activityBill = activities(actNames, cost, selected, place, people);

    cout << "Enter the days you want to stay: ";
    cin >> stay;

    int accomodationBill = accomodation(stay, place, people, stayRate);
    int foodBill = food(stay, place, people, mealRate);
    int bill = transportation + activityBill + accomodationBill + foodBill;

    cout << "\nYour total bill is Rs " << bill << endl;
    cout << "Accommodation = " << accomodationBill << endl;
    cout << "Transportation = " << transportation << endl;
    cout << "Food bill = " << foodBill << endl;
    cout << "Activity cost = " << activityBill << endl;

    if (bill > budget)
    {
        cout << "OVER BUDGET" << endl;
        cout << "Exceeded by PKR " << bill - budget << endl;
    }
    else
    {
        cout << "WITHIN BUDGET" << endl;
        cout << "Remaining PKR " << budget - bill << endl;
    }
}

int main()
{
    const string destinationNames[DESTINATIONS] = { "Murree", "Hunza", "Swat", "Naran" };
    const int accommodationRate[DESTINATIONS] = { 9000, 12000, 8000, 10000 };
    const int transportRate[DESTINATIONS] = { 4000, 15000, 6000, 8000 };
    const int foodRate[DESTINATIONS] = { 3000, 3000, 2000, 2500 };
    const string activityNames[ACTIVITIES] = { "Sightseeing", "Hiking", "Boating", "Museum", "Adventure" };
    const int activityCost[DESTINATIONS][ACTIVITIES] = {
        {500, 1000, 800, 300, 1500},   // Murree
        {700, 1200, 1500, 400, 2000},  // Hunza
        {400, 900, 1000, 350, 1800},   // Swat
        {600, 1500, 1200, 300, 2200} }; // Naran
    bool selected[ACTIVITIES] = { false };

    display();
    planTrip(destinationNames, accommodationRate, transportRate, foodRate,
        activityNames, activityCost, selected);

    return 0;
}
