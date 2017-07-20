# Intro

I experimented with a few different approaches to saving patient data and came to the conclusion that using a type of Observer pattern with JavaFX ChangeListeners will be the most accurate and require the least amount of work. 

The architecture focuses on reading patient data from the repository and writing patient data whenever a Patient object is created, updated, or removed. PatientChangeListener is added as a listener to PatientCollection and receives updates whenever one of these events occur. PatientChangeListener processes each changed Patient object and calls the PatientDao to act on that change by saving patient data or moving the patient's data file to the archive directory.

# Involved classes and workflow

## Patient and PatientCollection

The Patient object implements Serializable to support being saved to disk. PatientCollection creates an ObservableList when initialized and adds an anonymous callback that will fire update events whenever the changeable fields (last name, first name, status) change. The ObservableList natively fires added and removed events whenever items are added or removed, but the callback is required to fire updates when Patient objects change. PatientCollection itself does not add the listener; it just performs the setup for any listeners added. 

The primary use of the ObservableList in PatientCollection is as the backing table model for a JavaFX table component. In this case, it is for the list of patients in the PatientListView. Thus, the ObservableList has another changelistener that has been added behind the scenes by JavaFX. This listener doesn't impact our custom one.

## ViewManager

ViewManager, the app's main controller, instantiates a PatientChangeListener and attaches it to the PatientCollection. The app will function without this step but no patient data will be read or written.

## PatientChangeListener

This class is a controller with one purpose: receiving and acting upon change events from the PatientCollection. Whenever a list of changes is received the PatientChangeListener iterates over them, determining if a Patient object was added, updated, or removed. It acts upon these changes by calling methods of a PatientDao object. If the Patient was added or updated it calls the savePatient method, which writes the patient's data to the repository. If the Patient was removed, it calls the archivePatient method to move the patient's data to the archive repository. PatientChangeListener does not do any of the reading and writing itself; it's just an intermediary to connect changes to the PatientDao.

## PatientDao

Implementations of this class perform the actual work of reading and writing patient data. The dao can be called at application startup to read in the list of saved patients, if any. It will also create the repository when instantiated if it is not already present. It then reads and writes individual or lists of Patient objects that are passed to it. 

# Rejected methods

The first approach I tried out was to have the patient objects themselves call the dao. In theory this would be simplest, but it turned out to be overly complicated. Each object would need to have a reference to the dao, requiring any class that interacts with Patient objects to also have a reference to the dao. Also, Patient objects wouldn't be able to call the dao when deleted; that would have to be done by PatientCollection and/or the PatientListViewController. This approach may also have required calling the dao on shutdown. It ultimately proved to be complicated and brittle.

The second approach was similar to the first but instead involved calling the dao within PatientCollection. This was better because only that class would need a reference to the dao, but required all interactions with Patient objects to go through the controller. That approach became complicated and also required each involved method to get a reference to a Patient object before acting on it and passing that to the dao. This also turned out to be unwieldy.

The third approach was to have ViewManager control all of this but I rejected that as it would require every view controller to interact with ViewManager when changing patient data.

The Observer pattern, explained above, turned out to be the best solution as it required very little change to the Patient and PatientCollection objects to implement, could have its own controller that did not need to interact with other controllers, does not require explicit calls to methods when patient objects are changed, and allows to immediate, automatic processing of changes. The downside is that the initial implementation was a bit involved, but yielded a huge advantage in that the listener and model objects don't need to be altered if we change how we save data or most application architecture. It's straightforward but does have a bit of a learning curve. However, it theoretically can be pretty much left alone and ignored now that it's implemented.