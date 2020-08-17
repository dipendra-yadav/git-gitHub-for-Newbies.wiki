                       Welcome to the git-gitHib-for-Newbies :)
***



     **Agenda**


*    _Version control- what and why?_
*    _version control Tools_
*    _Github and Git_
*    _Git features_
*    _Git operations and commands_

Version control system  avails collobaration,provides you a shared workspace,we can visualize everyone’s work Properly,We can get notification who has contributed what,so as a result our project will always  evolve as a whole,because there won’t be much conflict..

Why use vcs?
How much wuld u save? Would u just save the changes that u made or would u change the entire Project?
If u only  save the changes ..it would be very Hard  for you to view the entire Project at a time..and if u save the entire project evry time there would be a large amount of redundant data lying around..because u would  be  saving the same and same code every time which may not be changes every time..wasting space..and how do u actually Name these version?
Even u are a very organized person  and u come up with a very comprehensive naming schemes..as the projects grows and so many variants would become..there is a  pretty good chance that u will actually loose track of Naming them..and finally How would u know what  exactly the difference between these diff versions..?

Version control system  solves all of the above problems..it always acknowledges that there is only one Project..There is only one version on ur disk….

Git/SVN/CVS/mercurial are some popular  version control systems available.
CVS (concurrent version system),Apache  Subversion(SVN)(these  two are centarlized version control Tool)-it means that they do not provide all the  developers a Local Copy,this means all the collaborators are contributing to the central repository only,and its kind of become a little obsolete,as every one  prefers a distributed  version control system.
and there comes the  Git,Git is open source.

As Every developer first commit changes to the local repository..and then push those changes to the central repository.
Git allow's us to create Local repositories.

Git hub is a code hosting platform for version control collaboration..so "GITHUB"  is  a company that allows you to host ur central repository on remote server( we can say github is a social network for developers..)

Git is distributed
Git is compatible with existing  version control system say  Apache SVN(using GIT-SVN)
Git is fast(written in c,hence it reduces all the run time overheads…and makes all the processing very fast..) 
Git is Non linear-It follows the Tree Graph(Non linear data structure)
Git supports Branching and merging,Master Branch always contains production quality code
Git uses compression Techniques (Lossless compression Techniques on client's side)
Git is open source
Git is realiable,secure,economical


             Git work flow/Operations and commands with  Powershell
1. git init                                 // to create a  Local Repository_
1. git add remote origin "github-url"       //sync Local  to cloud_
1. git pull origin master                   //pulling _
1. git status                            _
1. git add   "file-Name.extension"          //indexing/staging(ready to commit)_
1. git  commit -m " some Relevant message"  //commit to Local repo_
  
  

1. git add -A                              // adding many file to  staging_
1. git commit -a                           //committing multiple file all at once_
1. git log                                 //see the logs_


 **Parallel development**
1.  git branch   "branchName"               //create branch
1.  git checkout "branchName"               //switch to branch
1.  git checkout  master                    
1.  git merge    "branchName"              //to merge a branch we need to come up to Master first



   
@Deependra
