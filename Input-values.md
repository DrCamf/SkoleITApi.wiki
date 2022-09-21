CreateLogins(IN userName varchar(128), IN passWord varchar(128), OUT lid int)      
AddStudentToLogin(IN lid int, IN studid int)                             
AddTeacherToLogin(IN lid int, IN studid int)                        
GetStudentInfoShort(IN studName varchar(128))                                    
AddStudentInfo(IN fName varchar(128), IN sName varchar(128), IN Phonen1 int, IN Phonen2 int, IN sEmail varchar(128), IN pEmail varchar(128), In pic varchar(128), IN postid int, IN instid int, IN birth DATE, IN adr varchar(128))                                  
GetSkemaDay(IN whenday date, IN userid int)                                         
GetStudentCard(IN userid int)                                     
GetStudentInfoLong(IN studName varchar(128))     
GetStudentGrades(IN userid int)


                        