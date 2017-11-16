Welcome to the XNATConnect wiki!

## MULTIPROCESSING REQUIRED

            `print("There are %d CPUs on this machine" % multiprocessing.cpu_count())`
            `active_subjects = [s for s in subjects if s.attrs.get('group') != 'withdrawn']`
            `subjects = list(active_subjects)`
            `start = time.time()`
            `total_tasks = len(subjects)`
            `tasks = []`
            `mm = multiprocessing.Manager()`
            `q = mm.dict()`
            `for i in range(total_tasks):`
                `p = multiprocessing.Process(target=op.processCounts, args=(subjects[i],q))`
                `tasks.append(p)`
                `p.start()`

            `for p in tasks:`
                `p.join()`

            `print "Finished:", time.time() - start, 'secs'`


            `print "*****All Counts:******"`
            `headers = ['Group','Subject', 'M/F'] + op.exptintervals.keys() + ['MONTH']`
            `print q.values()`
            `op.counts = pandas.DataFrame(q.values(), columns=headers)`
            `print op.counts`

