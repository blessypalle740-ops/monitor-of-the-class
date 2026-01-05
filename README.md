# monitor-of-the-class
# function definition
def count_notrepeated_ids(s):
    fre={}
    for ch in s:
        if ch in fre:
           fre[ch]+=1
        else:
            fre[ch]=1
        notrepeated_count=0
        for ch in fre:
            if fre[ch]==1:
               notrepeated_count+=1
    return notrepeated_count
s=input().strip()
print(count_notrepeated_ids(s))
