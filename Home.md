Welcome to the Hashing_Practice wiki!




#Counting frequencies of array elements
# Input :  arr[] = {10, 20, 20, 10, 10, 20, 5, 20}
# Output : 10 3
#          20 4
#          5  1
# Input : arr[] = {10, 20, 20}
# Output : 10 1
#          20 2 
def solve(arr):
    mp={} 
    for i in arr:
        if i in mp:
            mp[i]+=1 
        else:
            mp[i]=1 
    # for key,value in mp.items():
    #     print(f"{key} {value}")
    for x in mp:
        print(x, " ", mp[x])
arr=[30,10, 20, 20, 10, 10, 20, 5, 20]
print(solve(arr))
