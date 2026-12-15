# the analysis

## 1. What are the most demanded skills for the

top 3 most popular data roles?

To find the most demanded skills for the top 3
most popular data roles. I filtered out those
positions by which ones were the most popular, and
got the top 5 skills for these top 3 roles. This
query highlights the most popular job titles and
their top skills, showing which skills I should
pay attention to depending on the role I'm
targeting.

View my notebook with detailed steps here:

[02_skill_count.ipynb](final_project/02_skill_count.ipynb)

### Visualize Data  

```python
fig, ax= plt.subplots(len(job_titles), 1)

for i, job_title in enumerate(job_titles):
df_plot = df_skills_perc[df_skills_perc
['job_title_short'] == job_title] . head(5) [ ::- 1]
sns.barplot(data=df_plpt, x='skill_percent',
y='job_skills', ax=ax[i], hue='skill_count',
palette='dark:b_r')

plt.show()
```
