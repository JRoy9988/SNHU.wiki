/*
 * ClockFinal.cpp
 *
 *  Created on: Mar 22, 2020
 *      Author: jessica
 */
#include <iostream>

using namespace std;

class _24HourTime;  //declare the class 24 hour time and include the AM and PM

enum AMPM{      //initialize AM and PM

	AM, PM

}ampm;



class Time {

public:

		int hour;

		int minute;    //create the class for Time and include the variables and associated functions

		int second;

		virtual void addOneHour() = 0;

		virtual void addOneMinute() = 0;

		virtual void addOneSecond() = 0;
};

class _12HourTime : public Time {   // create the class 12hour time and include the corresponding variables, their assignments and the functions

	public:

	_12HourTime(int h, int m, int s){

			hour = h;

			minute = m;
   //assigning the variables
			second = s;

			ampm = AM;
	}

	void addOneHour(){

		if (hour == 11){

			hour = 0;

			ampm = ampm == AM ? PM : AM;   //creating the function to add one hour. The first part changes from AM to PM or the reverse depending on the hour.
		}
		else {

			hour += 1;
                           //This adds one hour if no AM or PM needs to be changed.
		}
	}

	void addOneMinute(){

		if (minute == 59){

			minute = 0;     // this function adds one minute, unless the mintues are at 59, then it adds one hour.

			addOneHour();

		}

		else{

			minute += 1;

		}
	}

	void addOneSecond(){

		if(second == 59){

			second = 0;
                                //this function adds one second, unless the seconds are at 59, in which then it adds one minute.
			addOneMinute();

	}
		else{

			second += 1;
		}

	}

	friend void displayTime(const _12HourTime&, const _24HourTime&);

};

class _24HourTime : public Time { // @suppress("Class has a virtual method and non-virtual destructor")

public:

	_24HourTime(int h, int m, int s) {

		hour = h;

		minute = m;                     // This sets the variables for the 24 hour time part of the clock.

		second = s;
	}

	void addOneHour() {

		if (hour == 23){      //This function changes the time for the 24 hour clock

			hour = 0;


		}
		else{

			hour += 1;
		}
	}
	void addOneMinute() {
		if (minute == 59){

			minute = 0;
                                  //This function adds one minute to the 24 hour time clock, unless it is at 59 and then it sets it to one hour.
			addOneHour();
		}
		else {

			minute += 1;
		}

	}
	void addOneSecond() {

		if (second == 59){

			second = 0;
                             //This function adds a second, unless the seconds are at 59 and then it adds one minute
			addOneMinute();
		}
		else {

			second += 1;

		}
	}

	friend void displayTime(const _12HourTime&, const _24HourTime&);
                