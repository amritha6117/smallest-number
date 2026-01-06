# smallest-number
n=int(input("Enter the Limit less than 9999999999"))
small=9999999999
for i in range(1,n+1):
    print("Enter",i,end='')
    a=int(input("th number:"))
    if a<small:
        small=a
    print("Smallest no.is:",small)
    output:
    Enter the Limit less than 99999999992
Enter 1th number:3
Smallest no.is: 3
Enter 2th number:6
Smallest no.is: 3
