로또의 최고순위와 최저순위 (20분소요)

class Solution {
    public int[] solution(int[] lottos, int[] win_nums) {
       
        
        int b = min(lottos,win_nums);
        int a = max(lottos,win_nums);
        
        int[] answer = {a,b};
    
        return answer;
    }
    
    public int max(int[] lottos, int[] win_nums){
        int result=0;
        int count=0;
        for(int i=0; i<lottos.length; i++){
           
            for(int f=0; f<win_nums.length; f++){
               
                 if(lottos[i]==0){
                    lottos[i]=win_nums[i];                
                 }
                
                if(lottos[i]==win_nums[f]){
                    count+=1;
                }
            }
        }
       switch(count){
             
           case 6: result=1; break;
           case 5: result=2; break;
           case 4: result=3; break;    
           case 3: result=4; break;    
           case 2: result=5; break;
           default: result=6; break;    
       }
        return result; 
    }
    
 public int min(int[] lottos, int[] win_nums){
          int result=0;
          int count=0;
          for(int i=0; i<lottos.length; i++){
           
            for(int f=0; f<win_nums.length; f++){
                
                if(lottos[i]==win_nums[f]){
                    count+=1;
                }
            }
          }
       switch(count){
             
           case 6: result=1; break;
           case 5: result=2; break;
           case 4: result=3; break;    
           case 3: result=4; break;    
           case 2: result=5; break;
           default: result=6; break;    
       }
        return result; 
        
    }
    
}



키패드 누르기 (1시간 반소요)

class Solution { public String solution(int[] numbers, String hand) {

    int[] rightF ={3,2} ; //오른손 현재위치
    int[] leftF = {3,0}; //왼손 현재위치              
    String answer = "";      
           
    int distantL=0;
    int distantR=0;
        
     //1,2,3,4,5,6,7,8,9,*,0,#
    int[][] pad = {{1,2,3},
                   {4,5,6},
                   {7,8,9},
                   {10,0,12}};  
    
       
          for(int n=0; n<numbers.length; n++){
             for(int i=0; i<pad.length; i++){
                 for(int j=0; j<pad[i].length; j++){
                
                     if(numbers[n]==pad[i][j]){
                         
                         if(numbers[n]%3==1){
                             leftF[0]=i;
                             leftF[1]=j;
                             answer+="L";
                             
                         }  else if(numbers[n]%3==0 && numbers[n]!=0){
                             
                             rightF[0]=i;
                             rightF[1]=j;
                             answer+="R";
                             
                         }  else {
                            distantL= Math.abs(leftF[0]-i)+Math.abs(leftF[1]-j);
                            distantR= Math.abs(rightF[0]-i)+Math.abs(rightF[1]-j);
                             
                             if(distantL<distantR){
                                  leftF[0]=i;
                                 leftF[1]=j;
                                 answer+="L";
                             } else  if(distantL>distantR){
                                  rightF[0]=i;
                                  rightF[1]=j;
                                  answer+="R";
                             } else {
                                 if(hand.equals("right")){
                                  rightF[0]=i;
                                  rightF[1]=j;
                                  answer+="R";
                                 } else{
                                       leftF[0]=i;
                                 leftF[1]=j;
                                 answer+="L";
                                 }
                             }
                             
                             
                         }                       
                         
                         
                     }
                     
                   }    
                }      
            }
     
   
    return answer;
}
}


크레인 인형뽑기 (2시간 반)

import java.util.Stack;

class Solution { public int solution(int[][] board, int[] moves) {

 Stack<Integer> buket = new Stack<Integer>();

 int count=0;
    
for(int m=0; m<moves.length; m++){
    loop:
    for(int i=0; i<board.length; i++){
        for(int j=0; j<board[i].length; j++){
           
                if(j+1==moves[m]&&board[i][j]!=0){
                    
                if(!buket.empty()){
                    
                    if(buket.peek()==board[i][j]){
                         buket.pop();
                         count+=2;                             
                        
                    } else{
                     buket.push(board[i][j]); 
                  
                    }
                } 
                  else{                        
                     buket.push(board[i][j]); 
                     
                }
                     board[i][j]=0;                       
                    break loop;
           }   
        }
       
    }         
}       
   
    int answer = count;
    return answer;
}
}


신규 아이디 추천

class Solution {
    public String solution(String new_id) {
        String answer = "";
        String temp = new_id.toLowerCase();

        temp = temp.replaceAll("[^-_.a-z0-9]","");
      
        temp = temp.replaceAll("[.]{2,}",".");     
      
        temp = temp.replaceAll("^[.]|[.]$","");             
      
        if(temp.isEmpty()){
            temp="a";
        }
       
        if(temp.length()>15){
            temp=temp.substring(0,15);
            temp=temp.replaceAll("[.]$","");
        }
      
        
        if(temp.length()<3){
            while(temp.length()!=3){                
                temp+=temp.substring(temp.length()-1);
                System.out.println(temp);
            }
        }
        
        answer=temp;
        return answer;
    }
}


음양더하기(5분소요)

class Solution {
    public int solution(int[] absolutes, boolean[] signs) {
        int answer = 0;
        for(int i=0; i<absolutes.length; i++){
            if(signs[i]==true){
            answer+=absolutes[i];
           }  else{
                answer-=absolutes[i];
            }
           
        }
        return answer;
    }
}

내적(3분소요)

class Solution {
    public int solution(int[] a, int[] b) {
        int answer = 0;
        
        for(int i=0;  i<a.length;  i++){
            answer+=a[i]*b[i];
        }
        
        
        return answer;
    }
}

소수 만들기(1시간 30분소요)

class Solution {
    public int solution(int[] nums) {
        int answer = 0;
        int result=0;
        for(int i=0; i<nums.length-2; i++){

            for(int k=i+1; k<nums.length-1;k++){
                           
                for(int l=k+1; l<nums.length; l++){
                    
                    result  = nums[i]+nums[k]+nums[l];
                    
                    for(int z=2; z<=result; z++){
                       
                        if(result%z==0&&z!=result){
                             break;                         
                       } else if(result==z){
                           answer+=1;
                       }
                                 
                    }
                }
              }
            }
       

        return answer;
    }
}

소수 만들기(1시간 30분소요)

class Solution {
    public int solution(int[] nums) {
        int answer = 0;
        int result=0;
        for(int i=0; i<nums.length-2; i++){

            for(int k=i+1; k<nums.length-1;k++){
                           
                for(int l=k+1; l<nums.length; l++){
                    
                    result  = nums[i]+nums[k]+nums[l];
                    
                    for(int z=2; z<=result; z++){
                       
                        if(result%z==0&&z!=result){
                             break;                         
                       } else if(result==z){
                           answer+=1;
                       }
                                 
                    }
                }
              }
            }
       

        return answer;
    }
}


완주하지 못한 선수


import java.util.*;

class Solution {
    public String solution(String[] participant, String[] completion) {       
         String answer = "";
      Arrays.sort(participant);
      Arrays.sort(completion);
       
        for(int i=0; i<completion.length; i++){
          
            if(!participant[i].equals(completion[i])){
                answer=participant[i];
                break;
            } 
            
        }
        
        if(answer==""){
            answer=participant[completion.length];
         }
       
        return answer;
}
}


K번째수

import java.util.Arrays;


class Solution {
    public int[] solution(int[] array, int[][] commands) {
        
        int[] answer = new int[commands.length];
           
        for(int i=0; i<commands.length; i++){
             int[] temp = array;
           temp = Arrays.copyOfRange(temp, commands[i][0]-1, commands[i][1]);
        
          Arrays.sort(temp);    
            answer[i]=temp[commands[i][2]-1];
            
        }
        
        return answer;
    }
}
