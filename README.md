# FIND-THE-INDEX-OF-THE-FIRST-OCCURANCE-IN-A-STRING
class Solution(object):     def strStr(self, haystack, needle):         # If needle is empty, return 0 as per LeetCode convention         if needle == "":             return 0                    for i in range(len(haystack) - len(needle) + 1):          if haystack[i:i+len(needle)] == needle:      return i         return -1           
