The following queries are based on GHTorrent database.  The SQL is for all repos, but the addition
of a where clause will make any of them specific to a certain repo:

This is some documentation about the GHTorrent database.  It contains a database schema and descriptions of the tables: http://ghtorrent.org/relational.html

## Number of Members per Project
Members are users with commit access to the repository.

	select count(distinct project_members.user_id) as num_members, projects.name as project_name, url
	from project_members join projects on project_members.repo_id = projects.id
	group by repo_id

## Commits from project members vs non-members
   Project members have commit rights for the repo.

### Number of Commits from Project Members

	select count(commits.id) as num_member_commits, projects.name as project_name, projects.url as url
	from
	commits
	join projects on projects.id = commits.project_id
	join users on commits.author_id = users.id
	join project_members on project_members.repo_id = projects.id
	where project_members.user_id = commits.author_id
	group by projects.id

### Number of Commits from non project members

	select count(commits.id) as num_commits, projects.name as project_name, projects.url as url
	from
	commits
	join projects on commits.project_id = projects.id
	join users on users.id = commits.author_id
	where (projects.id, users.id) not in
		(select repo_id, user_id from project_members)
	group by projects.id
	
## Total number of commits per project:

	select count(commits.id) as num_commits, projects.name as project_name, projects.url as url
	from commits 
		join project_commits on commits.id = project_commits.project_id
		join projects on projects.id = project_commits.project_id
	group by projects.id          
	
## Project Watchers

	select count(user_id) as num_watchers, projects.name as project_name, url
	from watchers
		join projects on watchers.repo_id = projects.id
	group by projects.id


### Activity Level of Contributors

For the purposes of this SQL, I have defined it as the number of commits to this repo per contributer.

The following query finds the total number of commits per repo per contributor.

	select project_commits.project_id as project_id, commits.author_id as author_id, count(project_commits.commit_id) as num_commits
		from commits
	    join project_commits on commits.id = project_commits.commit_id
	    join projects on projects.id = project_commits.project_id
	group by project_id, author_id

# Pull Requests

## Pull Requests Made vs Pull Requests Closed

### All pull requests that were created

	SELECT count(distinct pull_request_id) as num_opened, projects.name as project_name, projects.url as url
	FROM msr14.pull_request_history
	    join pull_requests on pull_request_history.pull_request_id = pull_requests.id
	    join projects on pull_requests.base_repo_id = projects.id
	where action = 'opened'
	group by projects.id
	
### Pull Requests Closed

	SELECT count(distinct pull_request_id) as num_closed, projects.name as project_name, projects.url as url
	FROM msr14.pull_request_history
	    join pull_requests on pull_request_history.pull_request_id = pull_requests.id
	    join projects on pull_requests.base_repo_id = projects.id
	where action = 'closed'
	group by projects.id
	
### Pull requests currently open

	SELECT count(distinct pull_request_id) as num_still_open, projects.name as project_name, projects.url as url
	FROM msr14.pull_request_history
	    join pull_requests on pull_request_history.pull_request_id = pull_requests.id
	    join projects on pull_requests.base_repo_id = projects.id
	where pull_request_id not in 
	    (SELECT pull_request_id
	    FROM msr14.pull_request_history
	    where action = 'closed')
	group by projects.id

### Pull Request Acceptance Rate (Merged over Opened)

    SELECT projects.name as project_name, DATE(date_created), CAST(num_approved AS DECIMAL)/CAST(num_open AS DECIMAL) AS approved_over_opened
    FROM (SELECT COUNT(DISTINCT pull_request_id) AS num_approved, projects.name AS project_name, DATE(pull_request_history.created_at) AS accepted_on
        FROM pull_request_history
            JOIN pull_requests ON pull_request_history.pull_request_id = pull_requests.id
            JOIN projects ON pull_requests.base_repo_id = projects.id
        WHERE action = 'merged'
        GROUP BY projects.id, accepted_on) accepted
    JOIN (SELECT count(distinct pull_request_id) AS num_open, projects.id as repo_id, DATE(pull_request_history.created_at) AS date_created
      FROM pull_request_history
          JOIN pull_requests ON pull_request_history.pull_request_id = pull_requests.id
          JOIN projects ON pull_requests.base_repo_id = projects.id
          WHERE pull_request_id IN
          (SELECT pull_request_id
          FROM pull_request_history
          WHERE ACTION = 'opened')
            GROUP BY projects.id, date_created) opened ON opened.date_created = accepted.accepted_on
     JOIN projects ON repo_id = projects.id

### Pull Requests Accepted

Assume that a pull request with a history record of being 'merged' has been accepted

pull_request table includes both head_repo_id and base_repo_id
base repo is where the changes will go
head repo is where the changes are coming from
http://stackoverflow.com/questions/14034504/change-base-repo-for-github-pull-requests

Since we are talking about the approval of pull requests, I will choose the base repo since that is where the changes are going.
	
Note: some of these results look unusual, in that projects that I would believe would be very active have few approved pull requests.

Possibly these groups do not use pull requests as often and edit master directly?

	SELECT count(distinct pull_request_id) as num_approved, projects.name as project_name, projects.url as url
	FROM msr14.pull_request_history
		join pull_requests on pull_request_history.pull_request_id = pull_requests.id
		join projects on pull_requests.base_repo_id = projects.id
	where action = 'merged'
	group by projects.id
	
### Pull Requests Accepted Over Time

    SELECT COUNT(DISTINCT pull_request_id) AS num_approved, projects.name AS project_name, DATE(pull_request_history.created_at) AS accepted_on
    FROM pull_request_history
        JOIN pull_requests ON pull_request_history.pull_request_id = pull_requests.id
        JOIN projects ON pull_requests.base_repo_id = projects.id
    WHERE action = 'merged'
    GROUP BY projects.id, accepted_on


### Pull Requests Rejected

Assume that a pull request with a history record of being 'closed' but lacking one of being 'merged' has been rejected.

	SELECT count(distinct pull_request_id) as num_rejected, projects.name as project_name, projects.url as url
	FROM msr14.pull_request_history
		join pull_requests on pull_request_history.pull_request_id = pull_requests.id
		join projects on pull_requests.base_repo_id = projects.id
	where action = 'closed' AND pull_request_id not in 
		(SELECT pull_request_id
		FROM msr14.pull_request_history
		where action = 'merged')
	group by projects.id

## Contributor Diversity
### Total number of organizations by project making pull requests (approved or not):

	SELECT count(distinct org_id) as num_organizations, projects.name as project_name, url
	FROM
		organization_members
	    join users on organization_members.user_id = users.id
	    join pull_request_history on pull_request_history.actor_id = users.id
	    join pull_requests on pull_request_history.pull_request_id = pull_requests.id
	    join projects on pull_requests.base_repo_id = projects.id
	WHERE pull_request_history.action = 'opened'
	group by projects.id

Alternately, using the "company" field in the users table instead of the organization:

	SELECT count(distinct company) as num_companies, projects.name as project_name, url
	FROM
	    users
	    join pull_request_history on pull_request_history.actor_id = users.id
	    join pull_requests on pull_request_history.pull_request_id = pull_requests.id
	    join projects on pull_requests.base_repo_id = projects.id
	WHERE pull_request_history.action = 'opened' 
	GROUP BY projects.id
	
### Number of organizations by project making pull requests that are approved:

	SELECT count(distinct org_id) as num_organizations, projects.name as project_name, url
	FROM
		organization_members
	    join users on organization_members.user_id = users.id
	    join pull_request_history on pull_request_history.actor_id = users.id
	    join pull_requests on pull_request_history.pull_request_id = pull_requests.id
	    join projects on pull_requests.base_repo_id = projects.id
	WHERE pull_request_history.action = 'opened'
		AND pull_requests.id in
	    (SELECT pull_request_id 
			from pull_request_history
		where action = 'merged')
	group by projects.id

### Average comments per pull request by project

	select avg(num_comments), project_name, url
	from
	(
		(select count(pull_request_comments.comment_id) as num_comments, projects.id as project_id, projects.name as project_name, projects.url as url, pull_requests.id as pull_request_id
		from pull_request_comments
			join pull_requests on pull_requests.id = pull_request_comments.pull_request_id
			join projects on projects.id = pull_requests.base_repo_id
		group by projects.id, pull_requests.id) comment_nums
	)
	group by project_id
	
### Average unique users commenting per pull request by project

	select avg(num_users) as average_num_users_commenting_per_pull_request, project_name, url
	from
		(
		select projects.id as project_id, projects.name as project_name, 
				projects.url as url, pull_requests.id as pull_request_id,
				count(distinct users.id) as num_users
			from pull_request_comments
				join pull_requests on pull_requests.id = pull_request_comments.pull_request_id
				join projects on projects.id = pull_requests.base_repo_id
				join users on pull_request_comments.user_id = users.id
		group by projects.id, pull_requests.id
		) as user_count
	group by project_id

### Number of Comments and Pull Requests Opened per Day

    SELECT projects.name, date_created, num_of_com, num_open
      FROM (SELECT projects.id AS project_id, DATE(pull_request_comments.created_at) AS created_at, COUNT(pull_request_comments.comment_id) AS num_of_com
           FROM pull_requests
           JOIN projects ON projects.id = pull_requests.base_repo_id
           JOIN pull_request_comments ON pull_request_comments.pull_request_id = pull_requests.id
           GROUP BY project_id, created_at) comments
    JOIN (SELECT count(distinct pull_request_id) AS num_open, projects.id as repo_id, DATE(pull_request_history.created_at) AS date_created
          FROM pull_request_history
          JOIN pull_requests ON pull_request_history.pull_request_id = pull_requests.id
          JOIN projects ON pull_requests.base_repo_id = projects.id
          WHERE pull_request_id NOT IN
          (SELECT pull_request_id
          FROM pull_request_history
          WHERE ACTION = 'closed')
            GROUP BY projects.id, date_created) open ON open.date_created = comments.created_at AND comments.project_id = open.repo_id
     JOIN projects ON projects.id = comments.project_id


# Issues

## Issue Response Rate

### Average days an issue tagged with 'bug' exists until a project member comments:

	SELECT avg(time_to_member_comment_in_days) as avg_days_to_member_comment, project_name, url
	FROM
	(
		SELECT DATEDIFF(earliest_member_comment, issue_created) time_to_member_comment_in_days, project_id, issue_id, project_name, url
		FROM
			(SELECT projects.id as project_id, 
					MIN(issue_comments.created_at) as earliest_member_comment, 
					issues.created_at as issue_created, 
					issues.id as issue_id, projects.name as project_name, url
			FROM msr14.repo_labels
				join projects on repo_labels.repo_id = projects.id
				join issue_labels on issue_labels.label_id = repo_labels.id
				join project_members on projects.id = project_members.repo_id
				join issues on issue_labels.issue_id = issues.id
				join issue_comments on issue_comments.issue_id = issues.id
			where repo_labels.name = 'bug'
				and issue_comments.user_id = project_members.user_id
			group by issues.id) as earliest_member_comments) as time_to_member_comment
	group by project_id
	
### Average days an issue (any tag or no tag) exists until a project member comments:

	SELECT avg(time_to_member_comment_in_days) as avg_days_to_member_comment, project_name, url
	FROM
	(
		SELECT DATEDIFF(earliest_member_comment, issue_created) time_to_member_comment_in_days, project_id, issue_id, project_name, url
		FROM
			(SELECT projects.id as project_id, 
					MIN(issue_comments.created_at) as earliest_member_comment, 
					issues.created_at as issue_created, 
					issues.id as issue_id, projects.name as project_name, url
			FROM projects
				join project_members on projects.id = project_members.repo_id
				join issues on issues.repo_id = projects.id
				join issue_comments on issue_comments.issue_id = issues.id
			where issue_comments.user_id = project_members.user_id
			group by issues.id) as earliest_member_comments) as time_to_member_comment
	group by project_id

### Time between opening and a committer responding to an issue

```sql
SELECT issues.id                       AS "issue_id", 
       issues.created_at               AS "created_at",
       MIN(issue_comments.created_at)  AS "responded_to"
FROM issues
JOIN issue_comments
ON issue_comments.issue_id = issues.id
WHERE issue_comments.user_id IN 
    (SELECT users.id
    FROM users
    JOIN commits
    WHERE commits.author_id = users.id
    AND commits.project_id = 78852)
AND issues.repo_id = 78852
GROUP BY issues.id
```

## Issues submitted vs issues closed

### Total issues by project

	select count(issues.id) as total_issues, projects.name as project_name, projects.url as project_url from
	issues join projects
	on issues.repo_id = projects.id
	group by projects.id

### Total closed issues by project

	select count(distinct issues.id) as total_issues, projects.name as project_name, projects.url as project_url 
	from    
	issues join projects
	on issues.repo_id = projects.id
	join issue_events
	on issue_events.issue_id = issues.id
	where issue_events.action = 'closed'
	group by projects.id

### Table of Open and Closed Times

The query does not account for reopening times, which is why some issues seem to have multiple closing times

    SELECT projects.name, issues.id, issues.created_at as opened, closed.created_at as closed, url
        FROM projects
          JOIN issues 
          ON projects.id = repo_id
          LEFT OUTER JOIN (SELECT * FROM issue_events
          WHERE issue_events.action = "closed") closed
          ON issues.id = closed.issue_id


### Number of Open Issues (current)

	SELECT count(distinct issue_events.issue_id) as num_open_issues, projects.name as project_name, url as url
	FROM msr14.issue_events
		join issues on issues.id = issue_events.issue_id
		join projects on issues.repo_id = projects.id
	where issue_events.issue_id not in
		(SELECT issue_id FROM msr14.issue_events
		where action = 'closed')
	group by projects.id



### Average Comments per Issue per Project

	SELECT avg(avg_num_comments), project_name
	FROM
	(
		SELECT count(comment_id) as avg_num_comments, projects.name as project_name, projects.id as project_id
		FROM msr14.issue_comments
			join issues on issue_comments.issue_id = issues.id
			join projects on issues.repo_id = projects.id
		GROUP BY projects.id, issues.id
	) as comments_per_issue
	GROUP BY project_id

### Number of Issue Comments Over Time
    
    SELECT projects.name as project_name, COUNT(issue_comments.comment_id), DATE(issue_comments.created_at) AS date_commented
    FROM issue_comments
        JOIN issues ON issues.id = issue_comments.issue_id
        JOIN projects ON projects.id = issues.repo_id
        GROUP BY projects.id, date_commented

### Number of Comments per Issue 

    SELECT projects.name as project_name, issue_comments.issue_id, COUNT(issue_comments.comment_id)
        FROM issue_comments
        JOIN issues ON issues.id = issue_comments.issue_id
        JOIN projects ON projects.id = issues.repo_id
        GROUP BY issue_comments.issue_id

### Amount of time a closed issue was open before closing (excludes open issues)

[Information about MySQL date handling](https://dev.mysql.com/doc/refman/5.5/en/date-and-time-functions.html)
	
Days open by issue:

	select issue_id, open_date, closed_date, DATEDIFF(closed_date, open_date) as days_open, projects.name as project_name, url
	FROM
	(SELECT issues.id as issue_id, issues.created_at as open_date, issue_events.created_at as closed_date, repo_id
	FROM msr14.issue_events
		join issues on issues.id = issue_events.issue_id
	where action = 'closed') as closed_issues
	JOIN projects on projects.id = closed_issues.repo_id
	
Average days issue was open before closing by project:

	select avg(days_open) as average_days_til_issue_closed, project_name, url
	FROM
	(
		select DATEDIFF(closed_date, open_date) as days_open, projects.name as project_name, url, projects.id as project_id
		FROM
			(SELECT issues.id as issue_id, issues.created_at as open_date, issue_events.created_at as closed_date, repo_id
			FROM msr14.issue_events
				join issues on issues.id = issue_events.issue_id
			where action = 'closed') as closed_issues
		JOIN projects on projects.id = closed_issues.repo_id) as issues_days_open
	group by project_id

## Average amount of time currently open issues have been open (excludes closed issues):
	
	SELECT avg(date_difference) / 365.25 as average_in_years, avg(date_difference) as average_in_days, project_name, url
	FROM
	(
		SELECT CURDATE() as curr_date, open_date, DATEDIFF(CURDATE(), open_date) as date_difference, issue_id, project_name, url, project_id
		FROM
			(SELECT distinct issue_events.issue_id as issue_id, projects.name as project_name, url as url, issues.created_at as open_date, projects.id as project_id
				FROM msr14.issue_events
					join issues on issues.id = issue_events.issue_id
					join projects on issues.repo_id = projects.id
				where issue_events.issue_id not in
					(SELECT issue_id FROM msr14.issue_events
					where action = 'closed')
			) as open_issues
	) as date_diffs
	group by project_id
	
## Issue tags by project (all tags):
A note on this: I see some unusual results, such as projects with many issues but no "bug" tags.
A possibility is that some communities handle tags differently from others, and may use the "bug" tags more heavily than others.
This may become a problem in future queries I will write specifically targeting the "bug" tag (in that the results may not
be a good comparison between repos)
	
	SELECT count(issue_id) as num_issues_with_this_tag, repo_labels.name as tag, projects.name as project_name, url 
	FROM msr14.repo_labels
		join projects on repo_labels.repo_id = projects.id
		join issue_labels on issue_labels.label_id = repo_labels.id
	group by projects.id, repo_labels.id 

## Number of issues tagged as 'bug' by project:
	
	SELECT count(issue_id) num_bug_tags, repo_labels.name as tag, projects.name as project_name, url 
	FROM msr14.repo_labels
		join projects on repo_labels.repo_id = projects.id
		join issue_labels on issue_labels.label_id = repo_labels.id
	where repo_labels.name = 'bug'
	group by projects.id, repo_labels.id 


## Forks

### Number of direct forks for each project that is not itself a fork (does not take into account forks of forks)

	select base_projects.base_project_id, base_projects.name as base_project_name, 
	base_projects.url as base_project_url, count(forks.id) as num_forks from 

	(select * from projects) as forks

	right join

	(select id as base_project_id, name, url from projects
	where forked_from is null) as base_projects

	on forks.forked_from = base_projects.base_project_id

	group by base_projects.base_project_id

## Contributors for a project

```SQL
# Gets the count of types of contributions by user, only returning users who have interacted with a project in some way

SET @owner = "rails";
SET @repo  = "rails";

USE msr14; # Test database
# USE ghtorrent; # Production database

SET @proj = (SELECT projects.id FROM projects INNER JOIN users ON projects.owner_id = users.id WHERE projects.name = @repo AND users.login = @owner);

SELECT * FROM

   (
   SELECT       users.id        as "user_id", 
	        users.login     as "login",
	        com.count       as "commits",
	        pulls.count     as "pull_requests",
	        iss.count       as "issues",
	        comcoms.count   as "commit_comments",
	        pullscoms.count as "pull_request_comments",
	        isscoms.count   as "issue_comments"
	        
   FROM users

   LEFT JOIN (SELECT committer_id AS id, COUNT(*) AS count FROM commits INNER JOIN project_commits ON project_commits.commit_id = commits.id WHERE project_commits.project_id = @proj GROUP BY commits.committer_id) AS com
   ON com.id = users.id

   LEFT JOIN (SELECT pull_request_history.actor_id AS id, COUNT(*) AS count FROM pull_request_history JOIN pull_requests ON pull_requests.id = pull_request_history.pull_request_id WHERE pull_requests.base_repo_id = @proj AND pull_request_history.action = 'merged' GROUP BY pull_request_history.actor_id) AS pulls
   ON pulls.id = users.id

   LEFT JOIN (SELECT reporter_id AS id, COUNT(*) AS count FROM issues WHERE issues.repo_id = @proj GROUP BY issues.reporter_id) AS iss
   ON iss.id = users.id

   LEFT JOIN (SELECT commit_comments.user_id AS id, COUNT(*) AS count FROM commit_comments JOIN project_commits ON project_commits.commit_id = commit_comments.commit_id WHERE project_commits.project_id = @proj GROUP BY commit_comments.user_id) AS comcoms
   ON comcoms.id = users.id

   LEFT JOIN (SELECT pull_request_comments.user_id AS id, COUNT(*) AS count FROM pull_request_comments JOIN pull_requests ON pull_request_comments.pull_request_id = pull_requests.id WHERE pull_requests.base_repo_id = @proj GROUP BY pull_request_comments.user_id) AS pullscoms
   ON pullscoms.id = users.id

   LEFT JOIN (SELECT issue_comments.user_id AS id, COUNT(*) AS count FROM issue_comments JOIN issues ON issue_comments.issue_id = issues.id WHERE issues.repo_id = @proj GROUP BY issue_comments.user_id) AS isscoms
   ON isscoms.id = users.id

   GROUP BY users.id
   ORDER BY com.count DESC
   ) user_activity

WHERE commits IS NOT NULL
OR    pull_requests IS NOT NULL
OR    issues IS NOT NULL
OR    commit_comments IS NOT NULL
OR    pull_request_comments IS NOT NULL
OR    issue_comments IS NOT NULL;
```

### Number of Contributors (committers) per Project:

GitHub defines contributors as those who have made "Contributions to master, excluding merge commits"

I do not see in the GHTorrent database schema a way to determine commits to master vs other branches,
Nor a way to differentiate merge commits from other commits.

Because of this, for the following SQL query I will define contributors as "users who have made a commit"

When viewing the table, one may notice that there is a separate author_id and committer_id for each commit
the commit author has written the code of the commit.
the commit committer has made the commit
example: author writes some code and does a pull request.  committer approves/merges the pull request

For the following SQL, I am considering the author to be the contributor.

	select projects.name as project_name, projects.url as url, count(distinct commits.author_id) as num_contributers
	from commits 
	join project_commits on commits.id = project_commits.commit_id
	join projects on projects.id = project_commits.project_id
	group by project_commits.project_id

##Location
All of this rely on the user inputted location, so there are unusable values, but an api should be able to map the locations 

###Member locations
     	
    SELECT project_members.user_id, projects.name as project_name, url, users.location
	from project_members
        JOIN projects on project_members.repo_id = projects.id
        JOIN users on users.id =  project_members.user_id


###Number of commits by location
This could be useful in creating a commit heat map.

      SELECT projects.name as project_name, users.location, COUNT(users.location)
           FROM commits
           JOIN project_commits on commits.id = project_commits.commit_id
           JOIN projects on projects.id = project_commits.project_id
           JOIN users on users.id = commits.author_id
           GROUP BY projects.id, users.location

###Contribution Diversity

Ratio of code committed by contributors other than original project initiator
Contributions are going up beyond the core team

The below query tries to discover the creator of the GitHub repository.  The assumption is that the first person to commit to a GitHub repository after it is created is the creator of the repository.

    SELECT projects.created_at as project_created, min(commits.created_at) as commit_created,
     users.name
    FROM projects
    JOIN project_commits on projects.id = project_commits.project_id
    JOIN commits on project_commits.commit_id = commits.id
    JOIN users on commits.author_id = users.id
    WHERE commits.created_at > projects.created_at
    group by projects.id

Next we need to figure out how many commits were made by that user.

    SELECT count(commits.id), projects.name, WEEK(commits.created_at)
    FROM users
    JOIN commits on users.id = commits.author_id
    JOIN projects on projects.id = commits.project_id
    WHERE (users.id, projects.id) IN
    	(SELECT user_id, project_id FROM
	    	(SELECT users.id as user_id, projects.id as project_id, min(commits.created_at) 
		    FROM commits
		    JOIN projects on projects.id = commits.project_id
		    JOIN users on commits.author_id = users.id
		    WHERE commits.created_at > projects.created_at
		    group by projects.id) as earliest_committers)
    GROUP BY projects.id, WEEK(commits.created_at)

Commits made by users other than that user:

    SELECT count(commits.id), projects.name, WEEK(commits.created_at)
    FROM users
    JOIN commits on users.id = commits.author_id
    JOIN projects on projects.id = commits.project_id
    WHERE (users.id, projects.id) NOT IN
	    (SELECT user_id, project_id FROM
		    (SELECT users.id as user_id, projects.id as project_id, min(commits.created_at) 
		    FROM commits
		    JOIN projects on projects.id = commits.project_id
		    JOIN users on commits.author_id = users.id
		    WHERE commits.created_at > projects.created_at
		    group by projects.id) as earliest_committers)
    GROUP BY projects.id, WEEK(commits.created_at)

### Reopened issues

Rate of issues closed but discussion continues or issues that were closed and re-opened

Reopened issues:

    select count(distinct issues.id) as total_reopened_issues, projects.name as project_name
    from    
    issues join projects
    on issues.repo_id = projects.id
    join issue_events
    on issue_events.issue_id = issues.id
    where issue_events.action = 'reopened'
    group by projects.id

issues with comments after issue is closed:

    select count(distinct comment_issue_id) as num_issues_with_comments_after_closed, comment_project_name as project_name
    from
    (select issues.id as comment_issue_id, projects.id as comment_project_id, issue_comments.created_at as comment_date, projects.name as comment_project_name
    from issue_comments
    join issues on issue_comments.issue_id = issues.id
    join projects on projects.id = issues.repo_id) as comment_issues
    join
    (select issues.id as closed_issue_id, projects.id as closed_project_id, issue_events.created_at as closed_date
    from    
    issues join projects
    on issues.repo_id = projects.id
    join issue_events
    on issue_events.issue_id = issues.id
    where issue_events.action = 'closed') as closed_issues
    on closed_issue_id = comment_issue_id AND comment_project_id = closed_project_id AND comment_date > closed_date
    group by comment_project_id

Issues with no comments after issue closed:

    select count(distinct issues.id) as num_issues_no_comments_after_close, projects.name as project_name
    from    
    issues join projects
    on issues.repo_id = projects.id
    join issue_events
    on issue_events.issue_id = issues.id
    where issue_events.action = 'closed' AND (issues.id, projects.id)
	    not in(
        select comment_issue_id, comment_project_id
	    from
	    (select issues.id as comment_issue_id, projects.id as comment_project_id, issue_comments.created_at as comment_date, projects.name as comment_project_name
	    from issue_comments
	    join issues on issue_comments.issue_id = issues.id
	    join projects on projects.id = issues.repo_id) as comment_issues
	    join
	    (select issues.id as closed_issue_id, projects.id as closed_project_id, issue_events.created_at as closed_date
	    from    
	    issues join projects
	    on issues.repo_id = projects.id
	    join issue_events
	    on issue_events.issue_id = issues.id
	    where issue_events.action = 'closed') as closed_issues
	    on closed_issue_id = comment_issue_id AND comment_project_id = closed_project_id AND comment_date > closed_date)
    group by projects.id
